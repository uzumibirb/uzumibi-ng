# PicoRuby Rack Worker API

Each example replaces `app.rb` in a project created with the [setup skill](../SKILL.md). Run `cf dev` from the project root and use its printed URL for the HTTP checks below. Restart it after changing the build or binding configuration.

All three examples were verified over local HTTP with PicoRuby 4.0.5 and Worker runtime 0.11.0. [Tested picoruby-rack starter](https://github.com/uzumibirb/picoruby-rack/tree/5e9eb8579977b7f24f9ceb8e7f7b7898086e61bb)

## 1. Handle a Rack request

`REQUEST_METHOD` and `PATH_INFO` are strings. Return a three-element array containing the integer status, a hash of response headers, and a body such as an array of strings. Register the callable once. [Rack adapter contract](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/docs/rack-compatibility.md)

```ruby
app = lambda do |env|
  headers = { "content-type" => "text/plain" }
  if env["REQUEST_METHOD"] == "GET" && env["PATH_INFO"] == "/hello"
    [200, headers, ["Hello from Rack\n"]]
  else
    [404, headers, ["Route not found\n"]]
  end
end

Rackup::Handler::CloudflareWorker.run(app)
```

```sh
base=http://127.0.0.1:8787
curl -i "$base/hello"          # 200, Hello from Rack
curl -i -X POST "$base/hello"  # 404, Route not found
```

## 2. Read a Worker variable and persist it in KV

`ENV["GREETING"]` reads a Worker variable as a string. The request's `env["cloudflare.env"].CACHE_KV` resolves a KV namespace with `put(key, value)` and `get(key)`. A missing key returns `nil`. [Worker ENV](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/docs/cloudflare-env.md) · [KV API](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/docs/cloudflare-kv.md)

Merge these entries into the top-level `vars` and `kv_namespaces` in `wrangler.jsonc`. The build reads this file to generate the Ruby binding registry.

```json
{
  "vars": { "GREETING": "Hello from the Worker" },
  "kv_namespaces": [{ "binding": "CACHE_KV" }]
}
```

For a migrated project, put the matching entries in `worker.env` in `cloudflare.config.ts` (`bindings` is imported from `cf/config`). If you configure Wrangler before running `cf migrate`, the migration generates these entries. The example uses local KV under `cf dev`.

```ts
GREETING: bindings.text("Hello from the Worker"),
CACHE_KV: bindings.kv({}),
```

```ruby
app = lambda do |env|
  headers = { "content-type" => "text/plain" }
  cache = env["cloudflare.env"].CACHE_KV
  if env["REQUEST_METHOD"] == "POST"
    cache.put("greeting", ENV["GREETING"])
    [201, headers, ["Saved\n"]]
  elsif env["REQUEST_METHOD"] == "GET"
    value = cache.get("greeting")
    value ? [200, headers, [value]] : [404, headers, ["Missing\n"]]
  else
    [405, headers.merge("allow" => "GET, POST"), []]
  end
end

Rackup::Handler::CloudflareWorker.run(app)
```

```sh
base=http://127.0.0.1:8787
curl -i "$base/"          # 404, Missing (fresh local KV)
curl -i -X POST "$base/"  # 201, Saved
curl -i "$base/"          # 200, Hello from the Worker
```

## 3. Wrap a Sinatra app in Rack session middleware

Add both mrbgems in `build_config.rb` between `conf.cloudflare_worker!` and `conf.worker_export`. These revisions provide modular Sinatra routes and the KV-backed Rack session store. [Sinatra API](https://github.com/udzura/picoruby-sinatra-covers/tree/e7912a63fd8fb2b4d6784aa86c37eca6388ed0cc) · [Rack session store](https://github.com/udzura/picoruby-rack-sessions-cloudflare/tree/98a0d34bc6254a839de9abb6d21dee1bd6ff654b)

```ruby
conf.gem github: "udzura/picoruby-sinatra-covers",
         checksum_hash: "e7912a63fd8fb2b4d6784aa86c37eca6388ed0cc"
conf.gem github: "udzura/picoruby-rack-sessions-cloudflare", branch: "main",
         checksum_hash: "98a0d34bc6254a839de9abb6d21dee1bd6ff654b"
```

Add `{ "binding": "SESSIONS" }` to `kv_namespaces` in `wrangler.jsonc` and `SESSIONS: bindings.kv({})` to `worker.env` in `cloudflare.config.ts`. The middleware loads the session into `env["rack.session"]` before Sinatra handles the request and saves changes afterward. Register the wrapped object. The `secure: false` option below is for this local HTTP example. Omit it on HTTPS to use the store's secure default.

```ruby
class App < Sinatra::Base
  set :sessions, false

  post "/name/:name" do
    env["rack.session"]["name"] = params[:name]
    "Saved\n"
  end

  get "/name" do
    (env["rack.session"]["name"] || "Guest") + "\n"
  end
end

app = Rack::Session::CloudflareKV.new(App, { binding: "SESSIONS", secure: false })
Rackup::Handler::CloudflareWorker.run(app)
```

```sh
(
  set -e
  base=http://127.0.0.1:8787
  jar=$(mktemp)
  trap 'rm -f "$jar"' EXIT
  curl -q -fsS -c "$jar" -X POST "$base/name/Ada"  # Saved
  curl -q -fsS -b "$jar" "$base/name"              # Ada
  curl -q -fsS "$base/name"                        # Guest
)
```
