# Outpace

**Open-source peer-to-peer streaming, without proprietary engine binaries.**

Outpace is an independent streaming engine written from scratch in Rust. Watch,
broadcast and seed public, unencrypted Ace Stream streams with a headless binary
on Linux, macOS, Windows or Docker. Serve video over HTTP as MPEG-TS or HLS to
players such as VLC and mpv, or connect your own apps through the HTTP API.
Experimental support for public TVBus channels is off by default.

Use the engine on its own, manage it from a browser with the web dashboard, or run it on
a phone or TV with the Android app.

[Get started](https://github.com/outpace-stream/outpace-engine/wiki/Getting-Started) ·
[Documentation](https://github.com/outpace-stream/outpace-engine/wiki) ·
[Download the engine](https://github.com/outpace-stream/outpace-engine/releases/latest) ·
[Run the dashboard](https://github.com/outpace-stream/outpace-dash#run-with-docker-compose) ·
[Get the Android app](https://github.com/outpace-stream/outpace-android/releases/latest)

## Projects

| Project | What it does |
| --- | --- |
| [outpace-engine](https://github.com/outpace-stream/outpace-engine) | The Rust engine, daemon, CLI, HTTP API, HLS and broadcasting. |
| [outpace-dash](https://github.com/outpace-stream/outpace-dash) | Web dashboard, in its own container: watch, monitor and manage one or more engines. Early release. |
| [outpace-android](https://github.com/outpace-stream/outpace-android) | Companion app for phones, tablets and Android TV. Runs the engine on the device or connects to one elsewhere. |
| [homebrew-outpace](https://github.com/outpace-stream/homebrew-outpace) | Homebrew tap for macOS and Linux. |
| [scoop-outpace](https://github.com/outpace-stream/scoop-outpace) | Scoop bucket for Windows. |

## Take part

Bug reports, documentation improvements, testing and code contributions are welcome.
Read the [contributing guide](https://github.com/outpace-stream/outpace-engine/blob/main/CONTRIBUTING.md),
ask a question in [Discussions](https://github.com/outpace-stream/outpace-engine/discussions),
or browse the [good first issues](https://github.com/outpace-stream/outpace-engine/labels/good%20first%20issue).

Outpace is licensed under [AGPL-3.0-or-later](https://github.com/outpace-stream/outpace-engine/blob/main/LICENSE).
It is not affiliated with or endorsed by Ace Stream or TVBus; the names describe protocol compatibility.
