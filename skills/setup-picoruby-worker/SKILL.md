---
name: setup-picoruby-worker
description: Set up a PicoRuby Rack application on Cloudflare Workers with the Cloudflare CLI (cf). Use for Uzumibi NG projects, including Sinatra routes, Rack sessions, Workers AI inference, or streaming responses with server-sent events (SSE).
metadata:
  version: "0.1.0"
---

# Set up a PicoRuby Rack Worker

## Create the project

Use the requested project name in place of `my-worker`. Start in its parent directory. If the destination already contains a PicoRuby app, inspect its build and configuration and resume at the first missing step.

Have Git, Node.js LTS with npm, Ruby 3.2+ with Bundler, and Emscripten 5+ (`emcc` and `emar`) on PATH. Check `cf --version`. The Cloudflare CLI is available as `npx cf` if a global installation is unavailable.

Use C3 for the scaffold step. It understands GitHub templates, sets the Worker name, and installs the project's Node dependencies. Plain `cf init` scaffolds a different Worker. [PicoRuby Rack template](https://github.com/uzumibirb/picoruby-rack)

```sh
npm create cloudflare@latest my-worker -- \
  --category remote-template --template uzumibirb/picoruby-rack \
  --template-mode git --no-deploy
cd my-worker
bundle install
bundle exec rake doctor
```

The first `doctor` fetches a PicoRuby release with its submodules. To reuse a prepared checkout, set `PICORUBY_ROOT` to its absolute path before running Rake.

## Enable cf and verify the Worker

The starter ships a Wrangler configuration with a custom Wasm build. If `cloudflare.config.ts` is absent, migrate from the generated project root before running `cf build` or `cf dev`. If the project already has a cf configuration, inspect it and proceed to verification. [Cloudflare migration guide](https://developers.cloudflare.com/cf/wrangler/migrate/)

```sh
cf migrate wrangler.jsonc --bundler wrangler --dry-run
cf migrate wrangler.jsonc --bundler wrangler
```

Check that `cloudflare.config.ts` points to `src/index.js` and carries over the Worker variables. In `wrangler.config.ts`, confirm that the build invokes `bundle exec rake build`, watches `app.rb` and `build_config.rb`, and imports `**/*.bin` as Data. Resolve any required migration items before continuing.

Keep `wrangler.jsonc` because the Ruby build reads it to generate the binding registry. When adding a binding after migration, use the same binding name and resource type in both `wrangler.jsonc` and `cloudflare.config.ts`. The first tells PicoRuby which Ruby proxy to expose. The second binds the resource to the Worker.

```sh
cf build
cf dev
```

From another shell, request `/` at the local URL printed by `cf dev`, for example `curl -i http://127.0.0.1:8787/`. For the unchanged starter, check for HTTP 200 and `Hello from PicoRuby on Cloudflare!`. For a customized app, exercise its route and check the expected body. Stop the dev server after verification unless the user wants it left running. Local setup ends here. Deploy with `cf deploy` only when requested.

## Choose the application components

When writing the first endpoint, see the [Rack Worker API reference](references/rack-worker-api.md) for runnable Rack, ENV and KV, and Sinatra session examples.

Edit the Rack app in `app.rb`. Register the final app (including any middleware) once with `Rackup::Handler::CloudflareWorker.run(app)`. Add optional mrbgems in the Worker cross-build in `build_config.rb`, after `conf.cloudflare_worker!` and before `conf.worker_export`. Rebuild and exercise each added feature locally.

- **Plain Rack.** The `picoruby-rack` starter already supplies the Ruby app, JS entrypoint and Rake build. For a stateless endpoint, edit its Rack callable and return `[status, headers, body]`.
- **Worker APIs and Wasm.** The starter's `build_config.rb` selects `picoruby-cloudflare-worker-wasm` 0.11.0 automatically. Consult the runtime docs at the revision selected by the build when using KV, D1 or another binding, or when debugging the Rack request/response adapter. Access bindings through `env["cloudflare.env"]`. Rebuild to regenerate the matched JS, Wasm and bytecode in `generated/worker/`. [Starter build configuration](https://github.com/uzumibirb/picoruby-rack/blob/5e9eb8579977b7f24f9ceb8e7f7b7898086e61bb/build_config.rb) · [Worker runtime and examples](https://github.com/udzura/picoruby-cloudflare-worker-wasm)
- **Sinatra routes.** Add `picoruby-sinatra-covers` using the revision in the bundled API reference. Define a modular `App < Sinatra::Base` in `app.rb` and pass `App` to the handler. The supported subset includes GET/POST routes, named parameters and the JSON helper. [Sinatra subset and examples](https://github.com/udzura/picoruby-sinatra-covers)
- **Persistent Rack sessions.** Add `conf.gem github: "udzura/picoruby-rack-sessions-cloudflare", branch: "main"` when the app needs server-side session data between requests. This middleware works with either a plain Rack callable or a Sinatra app with built-in sessions disabled. [Session stores and examples](https://github.com/udzura/picoruby-rack-sessions-cloudflare)
  - For KV-backed sessions, configure the `SESSIONS` namespace binding and wrap the app with `Rack::Session::CloudflareKV.new(app, { binding: "SESSIONS" })`. KV reads are eventually consistent.
  - For Durable Object sessions, use `Rack::Session::DurableObject` with the `SESSION` binding. Expose the runtime's `PicoRubyDurableObject` class from the Worker entrypoint and configure its SQLite storage lifecycle in the cf configuration.
  - Register the wrapped app. Write a value to `env["rack.session"]` on one request, then send the returned cookie on a second request and verify the value. Use `secure: false` for a local HTTP test and keep secure cookies enabled for HTTPS.

## Workers AI

For chat, embeddings or model-specific inference, follow the [Workers AI guide](references/workers-ai.md). It covers binding configuration on both sides of the build, choosing the Ruby API for the model's output, and testing with a local stand-in or a live binding.

## Streaming and server-sent events

Use the [streaming and SSE guide](references/streaming-sse.md) when the client needs results before the request finishes. The starter supports both forwarding a Workers AI stream directly and producing SSE events in Ruby.
