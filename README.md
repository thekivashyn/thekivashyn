![Trí Nguyễn · @thekivashyn. Founder of Gióng, CTO at GreenZone.ai. A thin crescent above a dark horizon.](./assets/nightfall.svg)

I’m Trí, a developer from Vietnam. I’m the founder of [Gióng](https://giong.run), an async runtime for Rust, and the CTO of [GreenZone.ai](https://www.thegreenzone.ai), an AI company in Australia.

### Gióng

[![giong 1.6.30. One syscall per tick, not per operation. 17 crates on crates.io, about 0.03 system calls per request, HTTPS at 146.6k requests/s on one core against 81.2k for Axum, and 0 failed requests over 100 reloads in giong dev.](./assets/giong.svg)](https://giong.run)

In Vietnamese legend, Thánh Gióng lay silent for three years, then rose a giant the day his country called. The runtime carries his name because it does the same: it costs next to nothing while idle and uses every core the moment load arrives.

Gióng is a thread-per-core async runtime for Rust services. It is built on io_uring on Linux, falls back to epoll wherever io_uring is blocked, and runs every crate on macOS (kqueue) and Windows (I/O completion ports) too. It brings its own HTTP/1.1, HTTP/2 and HTTP/3 server and client, TLS, gRPC, QUIC, PostgreSQL, MySQL and Redis clients, a web framework and an MCP server, so a whole service runs on it with no Tokio underneath.

- **About 0.03 system calls per request.** A server built on epoll needs 2.
- **Measured against the Tokio crates it replaces**, one core each: HTTPS at 146.6k requests/s against 81.2k for Axum, PostgreSQL at 3.3 times tokio-postgres with a pool, MySQL at 5.1 times SQLx.
- **A developer kit in one command.** `giong new` writes a service that builds, passes its tests and serves from the first minute, on SQLite by default, so there is nothing to install or start. `giong dev` rebuilds on every save and swaps the new build in without dropping a request: 0 failed out of 102,061 over 100 reloads under load. `giong upgrade`, `giong doctor`, `giong ai init`, a dashboard, OpenAPI and request recording cover the rest.
- **Made for the agents that write your code.** Every error has a stable code, the cause and the fix, and `giong mcp` hands the whole kit to your coding agent as tools.

```sh
curl -fsSL https://giong.run/install.sh | sh    # or: cargo install giong-cli --locked
giong new api
cd api && giong dev
```

```rust
use giong::net::TcpListener;
use giong_http::{Request, Response, Server};

async fn handler(req: Request) -> Response {
    match (req.method(), req.path()) {
        ("GET", "/health") => Response::text("ok"),
        ("POST", "/echo") => Response::new(200).body(req.body().to_vec()),
        _ => Response::new(404),
    }
}

fn main() -> std::io::Result<()> {
    giong::Builder::new()
        .shutdown_on_signals(true)
        .build()?
        .run(|_worker| async {
            // One listener per core on the same port; the kernel spreads the connections.
            let listener = TcpListener::bind("0.0.0.0:8080").expect("bind");
            Server::new().serve(listener, handler).await;
        })
}
```

Gióng 1.6.30 is the current release. The API has been frozen since 1.0, and every 1.x release only adds: 1.1 brought gRPC, 1.2 macOS, 1.3 HTTP/3 and QUIC, 1.4 Windows, 1.5 the developer kit and every crate on Windows, 1.5.1 SQLite projects, `giong upgrade` and Unix sockets on Windows, 1.5.2 leaner connections (an idle TLS connection holds 5.2 KiB instead of 10.8), 1.5.3 leaner HTTP/2 (an idle HTTP/2 connection over TLS holds 6.2 KiB instead of 9.5) and release binaries with signed build provenance and an SBOM, 1.5.4 `fs::Root` for paths that must stay inside a directory, database passwords wiped from memory, and 31% less CPU per gzipped response with giong-web's `fast-gzip`, 1.5.5 a build store that keeps one copy of each dependency build for all projects (four projects: 401.3 MiB instead of 645.8), 1.5.6 a first build for new projects from the builds of your other projects (eight projects: 58.7 s instead of 131.0) and an HTTP/1.1 request in 22.7% fewer server instructions, 1.5.7 the first machine-checked proofs of Gióng's code (the `ipc` ring is safe whatever the other process writes; the proof found and fixed one bug on the way), 1.6.0 stable HTTP/3 with response priorities (an urgent 1 MiB response behind four others arrives in 157 ms instead of 655), task scopes whose deadlines io_uring enforces in the kernel, and a sandbox that keeps io_uring instead of turning it off, 1.6.1 cheaper spawns (a spawn in a burst of 64 takes 27% fewer instructions, 590 instead of 804), 1.6.2 QUIC sends that copy nothing (24% less server CPU per KiB, 8.35 Gbit/s over 4 connections against 7.33 for quinn) and a QPACK fix (a header-table instruction sent a byte at a time costs 1.1 ms of CPU instead of 15 s), 1.6.3 receive bundles for bulk streams (one worker receiving 8 streams moves 2.9 times as many bytes per second with 61% less CPU per GiB) and a leaner HTTP stack (a browser's request takes a third fewer instructions to serve), 1.6.4 adaptive receives (a saturated worker serves 12% more requests per second than 1.6.1 at 11% less CPU per request), record and replay (a failure seen once runs again, exactly, as often as needed) and PostgreSQL `LISTEN`/`NOTIFY`, 1.6.5 idle connections that park (an idle keep-alive connection holds 184 bytes instead of 1,214, less than Bun's 0.28 KiB in the same benchmark), 1.6.6 a quarter fewer system calls per request on epoll (6.0 instead of 8.0 per echo round trip), 1.6.7 giong's own threads and child processes off the pinned worker's CPU (20 CPU-heavy blocking jobs from a busy worker: 1.43-1.51 s instead of 2.88-2.97), 1.6.8 PostgreSQL `COPY` (a 1000 MiB load with 4.5 MiB of client memory, against 36.3 MiB for Bun) and dependency floors past their security fixes, 1.6.9 Gióng's own io_uring binding, sockets and TLS 1.3 record layer (an HTTPS request takes 13.3% fewer instructions, and an idle HTTPS connection holds 2,764 bytes instead of 5,004), 1.6.10 post-quantum TLS by default on Gióng's own ML-KEM-768 and X25519 (an ML-KEM-768 exchange takes 22.8 µs against 35.8 for aws-lc-rs) and Gióng's own JSON and deflate (a gzipped 1 MiB body decompresses in 46% less time), 1.6.11 Gióng's own P-384 (a certificate check takes 176 µs instead of 481 with *ring*) and memory given back after load (an HTTP server holds 3.33 MB 1.5 s after its load, against 3.79 for Tokio), 1.6.12 P-384 signatures in half the time of aws-lc-rs (34.5 µs against 68.5) and a second post-quantum key exchange, SecP384r1MLKEM1024, and 1.6.13 a WebSocket broadcast that holds under overload (a 1,000-user chat room on one core delivers 11.9M messages/s at 16 MB, against Bun's 8.3M at 79 MB), and 1.6.14 spawns and chains of tasks faster than Monoio (a spawn takes 38 ns instead of 55, against 44 for Monoio), 1.6.15 workers that keep up with a million tasks (a wake-up and poll takes 192 ns instead of 349, against 344 for Tokio), 1.6.16 the Tokio ecosystem pieces services reach for, built in: async `Mutex`, `Semaphore` and `watch` (1.2 to 2.5 times `tokio::sync` within a worker), metrics, multipart uploads (2.36 times multer), JWT, rate limits, Redis Cluster and Sentinel, PostgreSQL arrays, streams and failover, and a hang guard and overload control for when a worker stalls or load spikes, 1.6.17 a memory limit that keeps a service inside its container (42 of 54 allocation attacks survived, against 23 without), OpenTelemetry traces and MySQL row streaming, 1.6.18 a leaner core (a TCP round trip on epoll takes 9.8% fewer instructions, and a burst of spawns makes 0.04 allocations per spawn instead of 0.49) and `giong dev` tools an agent can wait on, 1.6.19 an opt-in LIFO slot (a round trip between two tasks while 64 others are runnable takes 66% fewer instructions) and 15 system calls per epoll connection instead of 19, 1.6.20 an io_uring worker that collects every completion the kernel deferred (16% more requests a second on one core over 64 connections, level with Monoio) and idle workers that show as idle on Linux 6.15 and newer, 1.6.21 a `giong dev --warm` build that can no longer end the dev server on macOS and a Redis `GET` that takes 32 fewer instructions, 1.6.22 request rescue in giong-http, opt-in: a worker with nothing to do answers the requests waiting behind a worker held up in one handler (with one request in 1,000 computing for 40 ms on three workers, the p99 of the short requests is 1.10 ms instead of 33.1, against 30.6 for axum on Tokio; a saturated server answers 14 to 16% fewer requests per second on io_uring while it is on), 1.6.23 giong-gateway, a gateway in front of local model engines (llama.cpp, Ollama, MLX, vLLM, SGLang) that speaks OpenAI's and Anthropic's APIs (46.3k requests/s on one CPU at 4.7 MiB idle, against 3.0k at 115.5 MiB for Bifrost and 61 at 478.7 MiB for LiteLLM; routing by prompt reads 14 to 18% fewer prompt tokens over two engines), 1.6.24 signed receipts for every answer the gateway gives, opt-in (each second's answers under one ML-DSA-65 post-quantum signature, checked offline) and the gateway measured in front of a real streaming engine (4.9 MiB and 48.3 ms of CPU per thousand tokens in front of llama.cpp, against 137.2 MiB and 146.3 ms for Bifrost and 520.0 MiB and 758.7 ms for LiteLLM), 1.6.25 a gateway queue that is fair between API keys, opt-in (beside one key's burst of 10,000 requests, five ordinary keys lose none of theirs and wait 1.5 s at p99 for a first token, against 14 lost and 27.2 s in arrival order), a gateway that seals its own process once it serves, and upstream keys kept in a key vault, 1.6.26 the gateway as a release binary anyone can rebuild to the same bytes (five targets, each built twice and shipped only if both builds match, with a bill of materials and signed provenance; eleven third-party crates compiled in, all named), 1.6.27 the gateway as an endpoint picker for Kubernetes (`giong-gateway epp`: a gateway built on Envoy asks it which pod serves a request, and it picks the pod that holds the conversation's prompt cache), a run queue of task blocks (a wake-up and poll among 16,000 tasks takes 43.4 ns instead of 50.0, against 66.8 for Tokio), and HTTP/2 and HTTP/3 request heads counted against the server's memory budget (13 KB sent could make a server keep 6.5 MB per connection), 1.6.28 large writes that reach the kernel at once on io_uring (64 KiB answers built for each request over 64 connections go from 54,500 to 67,300 requests a second on one core) and receives that wait in the driver for a buffer (64 KiB uploads over 8,000 connections from 30,100 to 44,500 requests a second), 1.6.29 OpenAI's and Anthropic's own APIs as engines of the gateway, with cache hints that cut the price of prompts sharing a system prompt to 0.21 times at Anthropic (measured with `claude-opus-5-5`), and waits on a socket that leave nothing behind when they are given up (200,000 receives given up on a silent socket hold 22 MB instead of 177 MB), and 1.6.30 an epoll driver that does not ask the kernel what it already knows (the PostgreSQL client makes three system calls a statement instead of four, and 20,000 tasks giving up an `accept` ten times over take 0.14 s against 0.25 s for Tokio), a read given up on io_uring that takes nothing arriving after it, and OpenAI's Responses API as a route of the gateway. Each number above has its method and raw data [in the repository](https://github.com/giong-run/Giong#benchmarks), next to the cases where Gióng is not ahead.

[giong.run ↗](https://giong.run) · [Source ↗](https://github.com/giong-run/Giong) · [Release 1.6.30 ↗](https://github.com/giong-run/Giong/releases/tag/v1.6.30) · [crates.io ↗](https://crates.io/crates/giong) · [Roadmap ↗](https://giong.run/roadmap/)

### Apps and small worlds

One of my browser games has a tram that crosses town while the players take their turns. The tram has nothing to do with the dice. I just wanted the place to feel lived in.

I build mobile apps, the APIs behind them, and the tools people use to run them. On a map, a pin takes one tap to open. Behind that tap there’s a database, an API, and a moderation screen where someone can correct the place you’re looking at. I like working on all three.

### What I want to leave here

I want to share more of the things I wish I’d found when I started: a small tool you can take apart, an example you can actually run, or the search result I needed three hours into debugging.

[Explore my public work ↗](https://github.com/thekivashyn?tab=repositories&q=&type=public&language=&sort=)

Built something with my code? Tag me on X [@tringuyenvnn](https://x.com/tringuyenvnn). I’d love to see what you made.
