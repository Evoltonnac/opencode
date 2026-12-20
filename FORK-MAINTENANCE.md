# NaiVerse OpenCode 2.6.5 candidate

Base: anomalyco/opencode v2.6.5 (224ee6e2b793f63aec5e52a31f3a96ae7349a738).
Apply this overlay to that tag; do not merge the previous fork wholesale.

- Legacy Codex browser and device sign-ins can advertise the direct subscription image route when the subscription catalog allows it (or is absent). An explicit alternate base URL wins. An OpenCode image-tool default pinned to `openai/gpt-image-2` never falls back to another provider; queued jobs recheck the active subscription credential before calling the provider. Other providers and explicit alternative image models follow upstream selection.
- A supervised child CLI can reuse its existing loopback service with `OPENCODE_LOCAL_SERVER_PORT` and the service's existing credential. Explicit `--server` and `--standalone` retain precedence. With no pin, the upstream lifecycle is unchanged.
- Appearance → Hide chat images replaces chat images with placeholders (Markdown uses alt text); it does not modify the messages or files. A browser with the old blur switch on inherits hiding before the first render. Browser settings stay in local storage. Workspace file views are outside the switch.
- Use the upstream Rune UI, shared MCP pool, provider discovery, compaction and transport. Do not reapply the legacy Solid UI, storage monitor, browser pairing UI, bespoke memory/transport patches or dependency pinning by default. Keep service/UI callers outside this repo validated separately.

Release gate: build the Rune Web bundle, embed it in the CLI, smoke-test browser reopen and image privacy, and re-run the offline memory case. A headless CLI build is not a deployment artifact.
