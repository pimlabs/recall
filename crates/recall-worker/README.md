# recall-worker

The merge worker of [Recall](https://github.com/pimlabs/recall), self-hosted
sync for Claude Code's auto memory. `cargo install recall-worker` gives you the
`recall-worker` binary; the repository above carries the Docker setup most
servers run it from, beside `recall-server`, and each release publishes Linux
builds of it. The client, for your machines, is
[`recall`](https://crates.io/crates/recall).

It runs as its own process so the server that faces the internet does not
hold a `claude` login: the worker enrolls as a device, takes merge jobs from
the server's queue, reconciles them with the local `claude` CLI, and posts the
result back. It has no inbound port. No Anthropic API key is involved; the
merge uses whatever account the CLI on that machine is logged in to.

What this crate contains is on [docs.rs](https://docs.rs/recall-worker), where
it is generated from the code. Repeating any of it here would only give it
somewhere to go stale.
