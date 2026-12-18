# Technical task: Device Monitor

**Build a desktop app that connects to simulated measurement devices, shows their live data on two screens, and records everything they measure.** Use Kotlin and Compose Desktop. Spend at most **6 hours**.

**The goal is not a working prototype. We want to understand how you think about design.** Work the way you would on a real project:

1. **Understand the task.** Read this brief and try the simulator.
2. **Write clear requirements.** Turn the brief into requirements that can be built and checked.
3. **Make assumptions** where things are not clear, and write each one down with its reason.
4. **Implement** what you planned, as far as the time allows.
5. **Document** your design and your decisions.

Commit as you go and keep the full git history: it is the proof of your thinking. You may use any kind of help, including AI tools.

## The task

A lab technician supervises up to 20 measurement devices during a shift. Build the app they use for it:

1. **Overview screen.** Finds the devices and shows each one with ID, type, current value with unit, and connection status: connecting, live, silent (connected, but no data for a while) or reconnecting. Readable with 1 device and with 20. Holds the Start and Stop button for the session. Before a session starts, it lists the devices found, without values.
2. **Device detail screen.** Opens from the overview. No chart is needed. Shows the connection state; the minimum, maximum and average value over the last 30 seconds; and counters of what happened since the session started: values received, values outside the normal range, status messages per level (INFO, WARN, ERROR), broken lines, lost lines, reconnects, device restarts and missing values.
3. **Session recording.** One click on Start connects to all devices and records everything they send until the user clicks Stop. A session is stored locally with its start and end time and, for each device, the values, status messages, disconnects, device restarts, and values that are missing and why. It survives an app restart; a session cut short by a crash is kept and marked incomplete.
4. **Failures handled visibly.** The app never crashes on bad input, reconnects on its own, and shows what is happening. Broken and lost lines are counted. No value a device measured may go missing without the app knowing.

**Suggested layout.** The sketches below show what each screen holds. Follow them, or change them if you have a better idea and explain why in `UX.md`. Visual polish is not scored: the default Material theme is fine.

```
OVERVIEW
+------------------------------------------------------------------+
| Device Monitor                        * REC 00:12:31   [ Stop ]  |
| 20 devices: 16 live, 2 silent, 1 reconnecting, 1 connecting      |
+------------------------------------------------------------------+
| +------------+ +------------+ +------------+ +------------+      |
| | DEV-01     | | DEV-02     | | DEV-03     | | DEV-04     |      |
| | Pressure   | | Pressure   | | Pressure   | | Pressure   |      |
| |  51.7 kPa  | |  49.2 kPa  | |   -- kPa   | |  50.3 kPa  |      |
| | LIVE       | | SILENT     | | RECONNECT. | | CONNECTING |      |
| +------------+ +------------+ +------------+ +------------+      |
|  ... all 20 devices visible; click a device to open its detail   |
+------------------------------------------------------------------+
```

```
DEVICE DETAIL
+------------------------------------------------------------------+
| <- Overview    DEV-02  Pressure  kPa  normal 40-60        LIVE   |
+------------------------------------------------------------------+
|  Current       49.2 kPa                                          |
|  Last 30 s     Min 47.9      Avg 50.6      Max 53.4              |
+------------------------------------------------------------------+
|  Since the session started                                       |
|  Values received    37,512     INFO messages        11           |
|  Outside range         420     WARN messages         4           |
|  Missing values          0     ERROR messages        1           |
|  Broken lines          188     Reconnects            2           |
|  Lost lines            451     Device restarts       0           |
+------------------------------------------------------------------+
```

**If time allows:** a designed look for empty (no devices found), loading and error on both screens.

**Not needed:** other screens (such as past sessions or settings), login, cloud sync, an installer.

## The simulator

`device-sim.jar` simulates the devices on your computer. Start it in a terminal with Java 21 and leave it running:

```
java -jar device-sim.jar --devices 5
```

| Option | Meaning | Default |
| --- | --- | --- |
| `--devices N` | number of devices, 1 to 50 | 5 |
| `--seed N` | repeat exactly the same values and events as an earlier run; the seed of each run is printed at start | random |
| `--help` | show the options | |

The simulator opens a discovery service on port 7000 and one port per device from 7001, on localhost only. Each device measures pressure 50 times per second while an app is connected to it. Like real hardware, the devices are not always reliable: connections drop, devices go silent or restart, and lines arrive broken or not at all.

## The protocol

Everything runs over TCP. Messages are UTF-8 text lines ending with a newline (`\n`), with fields separated by `;`. You can try it by hand with a terminal tool such as netcat: `nc localhost 7000`.

### 1. Find the devices

Connect to `localhost:7000`. You get one line, then the connection closes:

```
DEVICES;DEV-01:7001;DEV-02:7002;DEV-03:7003
```

### 2. Connect to a device

Connect to the device's port, for example `localhost:7001`. The first line describes the device:

```
HELLO;id=DEV-01;type=PRESSURE;unit=kPa;rate=50;min=40;max=60;boot=7F3A;next=1;buffer=3000
```

| Field | Meaning |
| --- | --- |
| `id`, `type`, `unit` | device ID, what it measures, unit of the values |
| `rate` | values per second |
| `min`, `max` | the normal range |
| `boot` | ID of the device's current run; it changes when the device restarts |
| `next` | sequence number of the first event the device sends on this connection |
| `buffer` | how many unconfirmed events the device can keep |

### 3. Lines from the device

After HELLO, the device sends one line per event:

| Line | Format | Example |
| --- | --- | --- |
| Data | `D;seq;timestamp;value` | `D;1042;1765890000123;51.7` |
| Status | `S;seq;timestamp;level;code;message` | `S;1043;1765890000140;WARN;SENSOR_DRIFT;Sensor needs calibration` |

- `seq` is the sequence number: one per event, shared by data and status lines, starting at 1 after each device restart.
- `timestamp` is in milliseconds since 1970 (Unix epoch). `value` always has one decimal.
- `level` is INFO, WARN or ERROR. Codes include CALIBRATION_OK, SELF_TEST_OK, SENSOR_DRIFT, TEMP_HIGH, SIGNAL_NOISY, SENSOR_FAULT and OVERPRESSURE, plus the protocol codes in section 5. A line that does not match these formats exactly is broken.

### 4. Commands to the device

Send commands on the same connection, one per line, each ending with `\n`:

| Command | Format | Effect |
| --- | --- | --- |
| Confirm | `ACK;seq` | all events up to and including `seq` are received; the device deletes them from its memory |
| Resend | `RESEND;from;to` | the device sends events `from` to `to` again |

Example (`←` from the device, `→` sent by the app):

```
← HELLO;id=DEV-01;type=PRESSURE;unit=kPa;rate=50;min=40;max=60;boot=7F3A;next=1;buffer=3000
← D;1;1765890000123;51.7
← D;2;1765890000143;51.9
← D;4;1765890000183;52.0
→ RESEND;3;3
← D;3;1765890000163;51.8
→ ACK;4
```

### 5. Device rules

- A device measures only while an app is connected to it.
- It keeps every event it sent until the event is confirmed with `ACK`.
- After a reconnect, it first sends the unconfirmed events again (starting at `next`), then new ones. The same event can arrive more than once.
- If it has nothing new to send and gets no `ACK` for about 2 seconds, it sends the unconfirmed events again.
- When it holds `buffer` unconfirmed events, it discards the oldest and reports it: `S;…;ERROR;BUFFER_OVERFLOW;Events 1-250 discarded`.
- A `RESEND` for events it no longer has is answered with `S;…;WARN;RESEND_UNAVAILABLE;Events 3-3 are no longer available`. An invalid command is answered with `S;…;WARN;PROTOCOL_ERROR;…`.
- It accepts one connection at a time; a new connection replaces the old one. If the connection drops, the device comes back on the same port; while it is down, connections are refused.
- After a restart, its unconfirmed events are gone, `boot` changes and `seq` starts again at 1.

### 6. Try it

**In a terminal** (macOS or Linux with netcat; on Windows use WSL or a telnet client). Lines you type are sent to the device:

```
$ nc localhost 7000
DEVICES;DEV-01:7001;DEV-02:7002;DEV-03:7003

$ nc localhost 7001
HELLO;id=DEV-01;type=PRESSURE;unit=kPa;rate=50;min=40;max=60;boot=7F3A;next=1;buffer=3000
D;1;1765890000123;51.7
D;2;1765890000143;51.9
...
RESEND;1;3          <- you type this and press Enter
D;1;1765890000123;51.7
D;2;1765890000143;51.9
D;3;1765890000163;51.8
...
ACK;3               <- you type this and press Enter
```

**In Kotlin**, receiving lines and sending commands with plain sockets:

```kotlin
import java.net.Socket

fun main() {
    // 1. Find the devices: one line, then the connection closes
    val devices = Socket("localhost", 7000).use { it.getInputStream().bufferedReader().readLine() }
    println(devices)                                    // DEVICES;DEV-01:7001;DEV-02:7002;...
    val port = devices.split(";")[1].substringAfter(":").toInt()    // 7001

    // 2. Connect to the first device
    Socket("localhost", port).use { socket ->
        val input = socket.getInputStream().bufferedReader(Charsets.UTF_8)
        val output = socket.getOutputStream().bufferedWriter(Charsets.UTF_8)
        println(input.readLine())                       // HELLO;id=DEV-01;...;next=1;buffer=3000

        // 3. Receive lines
        val received = List(5) { input.readLine() }
        received.forEach(::println)                     // D;1;1765890000123;51.7 ...
        val first = received[0].split(";")[1].toLong()  // sequence number of the first event, e.g. 1

        // 4. Send commands: one per line, ending with \n, then flush
        output.write("RESEND;$first;${first + 2}\n")   // RESEND;1;3
        output.flush()
        repeat(10) { println(input.readLine()) }        // D;1, D;2, D;3 arrive again, then new events

        output.write("ACK;${first + 2}\n")               // ACK;3
        output.flush()
    }
}
```

## What to hand in

One git repository, as a zip file or a link to a private repository:

| What | Contents | Size |
| --- | --- | --- |
| Git history | commits as you worked, from the first requirement to the last change, with clear messages; do not squash or rewrite it: it is the proof of your thinking | |
| `REQUIREMENTS.md` | your requirements, derived from this brief, each one clear and checkable; your assumptions where the brief is unclear, each with its reason; the questions you would ask a real customer | 1 to 2 pages |
| Code and tests | the app, with tests for the core logic (parsing, connection handling, storage) | |
| `README.md` | how to build and run; how you set up the project (modules, build, main dependencies) and why; known limitations; what you would do next; the time you spent | 1 page |
| `DESIGN.md` | architecture and module boundaries; the path of a value from the device to the screen; threading; storage; error handling; 2 to 3 short decision records | max 3 pages |
| `UX.md` | the main user flows; why the screens look as they do; how states and counters are shown; 3 screenshots: overview with 20 devices, device detail, an error state | 1 to 2 pages |
| `AI.md` | the help you used, AI tools included, and how; 3 to 5 prompt excerpts that mattered, including one where the AI was wrong and how you noticed; how you checked generated code | 1 to 2 pages |

## Rules

- **Stack:** JDK 21, Kotlin 2.x, Compose Multiplatform for Desktop, Gradle with the Kotlin DSL. The app starts with `./gradlew run` on macOS, Windows or Linux.
- **Libraries and storage:** your choice. Name the important ones in the README and say why.
- **Help:** any kind is allowed, including AI tools. Do not hand in code you cannot explain; at the interview we ask about any part of it.
- **Time box:** at most 6 hours. When the time is up, stop and write in the README what is missing and how you would do it.
- **Your work stays yours:** the task is made up for this interview. We use your code only to assess your application and delete it at the end if you ask.
