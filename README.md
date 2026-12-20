<p align="center"><img src="docs/icon.png" width="160" alt="Build Your TCP icon"></p>

<h1 align="center">Build Your TCP</h1>

<p align="center"><em>from bytes to a router, in a pocket network</em></p>

<p align="center"><strong>English</strong> · <a href="README.pt-BR.md">Português</a></p>

<p align="center">
A native macOS app where you build, piece by piece, the TCP/IP stack of two computers<br>
and watch it run on a simulated network: ARP, router, packet loss, sliding window, and retransmission, step by step.<br>
Then you write an HTTP/1.1 server on top of it, from the request line to chunked responses.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-26%2B-black?logo=apple" alt="macOS 26+">
  <img src="https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/SwiftUI-Liquid%20Glass-0A84FF" alt="SwiftUI">
  <img src="https://img.shields.io/badge/TypeScript-JavaScriptCore-3178C6?logo=typescript&logoColor=white" alt="TypeScript on JavaScriptCore">
</p>

![Welcome screen with the stack map](docs/screenshots/welcome.png)

## What's inside

- **6 checkpoints** with 91 tests. Each one is a piece of the stack: the byte queue, the reassembler, the receiver, the sender, the network interface with ARP, and the router. You write them in TypeScript right inside the app.
- **Pocket Network:** two computers on the same LAN (`ana` and `bia`), a router (`r1`), a server (`web`), and an unresponsive ISP. The engine runs everything on a virtual clock, frame by frame.
- **My pieces:** a toggle swaps the reference pieces for yours. The network runs your code, and if it breaks, the app points straight to the piece and line.
- **Sender & Retransmission:** the connection from the sender's perspective, with a sequence diagram, a tcptrace-style time × sequence chart, and the sender window.
- **Fundamentals:** five chapters to read before or alongside the checkpoints, with examples taken from real runs of the network.
- **4 challenges:** the entire stack under heavy loss, a slow reader, and two concurrent connections, with a virtual-clock deadline.
- **HTTP from Scratch:** five more chapters and 6 checkpoints with 74 tests that build an HTTP/1.1 server, inspired by [boot.dev's "Learn the HTTP Protocol in Go"](https://www.boot.dev/courses/learn-http-protocol-golang). The **HTTP Client** sends requests from `ana` to `web` through the pocket network and shows every byte that comes back.
- **English and Brazilian Portuguese:** interface, chapters, checkpoints, hints, and test messages exist in both. The app opens in Portuguese when it is the first language in macOS settings and in English otherwise; the **Language** menu (or the picker on the Welcome screen) switches live and remembers the choice.

## Build Your Stack

Each checkpoint includes a reading (why the piece exists and its golden rules), the spec and contract, a syntax-highlighted TypeScript editor, and a test suite. **⌘↩** runs the tests. Each test is a sequence of steps ("do this, check that"), and when a step fails the app shows the expected value, the actual value, and the line in your file.

![Reassembler checkpoint with the byte tape](docs/screenshots/checkpoint.png)

In the Reassembler, the byte tape shows byte by byte what your piece buffered alongside what the reference implementation would buffer. Hints unlock one at a time, and the solution is a click away (with confirmation).

| # | Piece | What it teaches |
| --- | --- | --- |
| 0 | `ByteStream` | a bounded byte queue |
| 1 | `Reassembler` | out-of-order substrings become a stream |
| 2 | `TCPReceiver` | 32-bit sequence numbers, ack, and window |
| 3 | `TCPSender` | window, timer, and retransmission |
| 5 | `NetworkInterface` | ARP, from IP address to MAC address |
| 6 | `Router` | longest-prefix match and TTL |

The numbering follows [Stanford's CS 144](https://cs144.github.io/), where the idea comes from. Checkpoint 4, which measures the real Internet, does not fit in a pocket network.

## Pocket Network

Four scenarios, each with a lesson: **Handshake**, **Mid-stream loss**, **Full window**, and **Routing**. The player advances one event at a time, and a sentence narrates what just happened. Frames fly along the wires, and clicking any frame opens the envelope layer by layer: Ethernet, IPv4, and TCP. The inspector shows the state of every connection, with sender and receiver side by side.

![Pocket Network in the Mid-stream loss scenario](docs/screenshots/network.png)

With **My pieces**, the engine runs the code you wrote instead of the reference implementation. If a piece throws an exception or returns something outside its contract, the simulation stops right there and tells you which piece failed.

## Sender & Retransmission

The same run, seen from the side sending data. On the left, the sequence diagram between `ana` and `web`: the lost arrow stops mid-wire with an ×, and the quiet time waiting for the timer collapses into a break (`≈ 1.0 s quiet`). On the right, the time × sequence chart plots sent segments, retransmissions, the ack staircase, and the window edge.

![Sender & Retransmission](docs/screenshots/sender.png)

Below sit the sender window in sequence numbers (acked, in flight, window room, lost), the queue of outstanding segments, and the timer state: RTO, deadline, consecutive retransmissions, and next seq.

## Fundamentals

Five concise chapters, in order: **Layers and envelopes**, **MAC, IP, and port**, **A full connection**, **Loss, window, and time**, and **What a real TCP adds**. All timings and numbers come straight from real runs of the scenarios.

![A full connection chapter](docs/screenshots/reading.png)

## Challenges

Unit tests inspect one piece at a time. Challenges test the entire stack together, combining the pieces you started with the reference stack for the rest. You win by delivering every byte intact and closing all connections before the deadline.

![Challenges](docs/screenshots/challenges.png)

| Challenge | Scenario | Deadline |
| --- | --- | --- |
| Burst | five consecutive segments dropped on their first pass | 8 s |
| Slow reader | `web` accepts 800 bytes and reads 100 every 100 ms | 20 s |
| Rush hour | `ana` and `bia` each send 20 KB to the same port, with 15% loss | 4 s |
| Lossy link | 64 KB over a link that drops one in every five segments | 100 s |

Packet drops are determined by a hash of the frame number, so every run is deterministic and you can compare your stack against the reference. Passing unit tests but missing a deadline usually points to a sender waiting longer than necessary.

## HTTP from Scratch

The second part puts an application on top of the stack. Five chapters cover the standard first: **What HTTP is**, **A stream, not messages**, **Inside the request**, **Responses and status**, and **Bytes, HTTP/2, and HTTP/3**. Then six checkpoints build the server `web` runs, with the same editor and the same kind of tests as the stack:

| # | Piece | What it teaches |
| --- | --- | --- |
| 1 | `parseRequestLine` | method, target, and version, and when a line is complete |
| 2 | `Headers` | field lines, case-insensitive names, repeated fields |
| 3 | `RequestParser` | a state machine fed in arbitrary pieces, body by `Content-Length` |
| 4 | `ResponseWriter` | status line, headers, and body, in that order |
| 5 | `ChunkedBody` | chunked transfer coding and trailers |
| 6 | `HTTPConnection` | the server: 400 for malformed requests, 500 when the handler breaks |

The order is inspired by boot.dev's course, which builds the same server in Go over a real socket. Here the socket is the pocket network: the bytes the server reads come out of your `Reassembler`, and the bytes it writes go out through your `TCPSender`.

![HTTP Client fetching a PNG](docs/screenshots/http-client.png)

The **HTTP Client** sends a request from `ana` and shows it next to the raw response, with CRLFs and non-ASCII bytes made visible, and below them what `ana` read: status, fields, the body as text, chunks, or an image. The requests cover a page, a POST echo, a 400, a chunked stream with a trailer, a binary PNG, a long page that loses a segment on the way, a malformed request, and one you type yourself. **My pieces** works here too, and **View in network** opens the same exchange in the Pocket Network, frame by frame.

## Running

Requirements: macOS 26 or newer and Xcode 26 (or the Swift 6.2 toolchain). Zero external dependencies.

```bash
git clone https://github.com/spider8/build-your-tcp.git
```

```bash
cd build-your-tcp && ./build.sh run
```

`build.sh` compiles in release mode, compiles the icon, and assembles `build/Build Your TCP.app`. With `run`, it also launches the app. You can jump straight to a screen, for example `./build.sh run -route sender`, `-route checkpoint:reassembler`, or `-route http-client -scenario http-chunked`. Additional launch flags are documented at the top of `build.sh`: `-lang en|pt` (forces a language for that run only), `-appearance dark`, `-scenario perda -step 36`, `-window 1440x900`, and `-test solution`, which runs tests or challenges on open without modifying saved progress.

The window requires at least 1160 × 732 pt (680 pt of content plus toolbar) with both sidebar and inspector open.

Progress (code for each checkpoint, hints shown, chapters read, challenges won) is kept separately for each language, because the starter code and its comments differ: `~/Library/Application Support/TCPdoZero/progress-en.json` for English and `progresso.json` for Portuguese, the file earlier versions already used. **Build Your TCP › Reset Progress…** erases the current language's progress after asking.

### Tests

```bash
swift test
```

The 65 tests (20 s) verify, in English and in Portuguese, that:

- every checkpoint's reference solution passes all tests and its starter code fails, in both parts;
- 62 plausible wrong answers (4 to 8 per checkpoint) fail at least one test in each language;
- an infinite loop times out only the test it runs in;
- all four scenarios and all four challenges run with the reference solutions loaded as student files;
- the reference passes every challenge, while a sender that never resets RTO misses the deadline;
- the reference server answers every HTTP request, the student's pieces replace the reference ones inside the server, and the client's message parser reports truncated bodies and broken chunks;
- both languages have the same checkpoints, hints, tests, and chapter sections, the same starter and solution code apart from comments, no Portuguese left in the English text, and no English in the Portuguese prose.

Two Node scripts also run the same stack outside the app:

```bash
node tools/check.mjs sender -v
```

```bash
node tools/sim.mjs perda desafio-rush
```

For an HTTP checkpoint, prefix its id with the part: `node tools/check.mjs http/request`. `check.mjs` runs a checkpoint's tests against both the solution and the starter code. `sim.mjs` runs scenarios and summarizes each execution.

## Architecture

- **SwiftUI** with macOS 26's visual language: `NavigationSplitView`, full-height translucent inspector, glass controls (`.glass`, `GlassEffectContainer`), and unified toolbar. Sender charts are drawn with `Canvas`.
- **AppKit** where SwiftUI doesn't reach: the code editor (`NSTextView` with line-number ruler and TypeScript highlighting).
- **JavaScriptCore** runs the stack and network engine. TypeScript is stripped with [Sucrase](https://github.com/alangpierce/sucrase) (MIT, bundled in `Resources/js/sucrase.js`). A watchdog (`JSContextGroupSetExecutionTimeLimit`) breaks infinite loops in student code.
- **Icon** in Icon Composer format (`Icon/AppIcon.icon`): a glass sequence diagram with SYN, ACK, and data crossing two lifelines, compiled by `actool` in `build.sh`.
- **TCPCore** is the testable core: JavaScriptCore bridge, checkpoints, simulation parser, and sender trace.

```
Sources/
  TCPCore/         JavaScriptCore bridge, checkpoints, simulation, challenges, language
  BuildYourTCP/    SwiftUI app: welcome, checkpoints, pocket network, sender, challenges, HTTP client
Resources/
  js/              stack.ts (reference stack), http.ts (reference HTTP server), net.ts (engine),
                   harness.ts (test runner)
  en/              English checkpoints (6) and Fundamentals readings (5); http/ has the HTTP part
  pt/              Portuguese checkpoints (6) and Fundamentals readings (5); http/ has the HTTP part
Tests/             TCPCore test suite
tools/             check.mjs and sim.mjs to run the stack in Node
Icon/              AppIcon.icon layered SVGs and build scripts
```

`gotchas.md` documents the pitfalls encountered along the way, from JavaScriptCore to SwiftUI.

## License

[MIT](LICENSE)
