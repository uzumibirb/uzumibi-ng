# Workers AI from PicoRuby

## Bind the service

The starter's Worker runtime includes `Cloudflare::AI`. Add the following top-level entry to `wrangler.jsonc`. The PicoRuby build uses the binding name and type to generate its registry.

```json
{ "ai": { "binding": "AI", "remote": true } }
```

Run the setup skill's `cf migrate` step if this is a fresh starter. For an already migrated project, add the matching entry to `worker.env` in `cloudflare.config.ts` and keep the existing Wrangler entry. Import `bindings` from `cf/config`. Run `cf build` after changing the binding.

```ts
AI: bindings.ai({ dev: { remote: true } }),
```

A real model call under `cf dev` runs on Cloudflare and uses the authenticated account's Workers AI quota. For account-independent tests, substitute the JS binding's `run(model, input, options)` with a fixture at the Worker boundary. Keep the Ruby app, generated binding registry and Wasm runtime in the test. [Cloudflare binding guide](https://developers.cloudflare.com/workers-ai/configuration/bindings/) · [Upstream local demo with a simulated AI binding](https://github.com/udzura/picoruby-cloudflare-worker-wasm/tree/0.11.0/examples/ai-stream#local-demo-without-an-ai-account)

## Choose a Ruby API by result shape

Resolve the binding inside the request with `Cloudflare::AI.from_env(env, "AI")` or `env["cloudflare.env"].AI`. Model IDs and input keys come from the model's schema. [Workers AI model catalog](https://developers.cloudflare.com/workers-ai/models/) · [PicoRuby Workers AI API](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/docs/cloudflare-ai.md)

| Task | Call | What the app receives |
| --- | --- | --- |
| Chat, classification, reranking, or another JSON result | `ai.run(model, input)` | A Ruby Hash or Array matching that model's output. For GLM chat, read `choices[0].message.content` from the result. For a classifier, inspect its label/score entries. |
| A text model returning a top-level `response` field | `ai.generate(model, input)` | A result with `.response`, optional `.usage`, and `.raw`. Choose `run` for a model that returns `choices`. |
| Embeddings | `ai.embed(model, { "text" => texts })` | A validated result with `.vectors`, `.count`, and `.dimensions`. Rows correspond to inputs in order. |
| Incremental chat output | `ai.run(model, input.merge("stream" => true))` | A host stream descriptor. Hand it to Rack as shown in the [SSE guide](streaming-sse.md). |

`run` also accepts a third Hash for per-call options. For an existing AI Gateway, for example, pass `{ "gateway" => { "id" => gateway_id } }` there. Put model parameters such as `messages` and `stream` in the second argument.

## Try buffered chat and embeddings

This standalone `app.rb` takes a plain-text POST body. It returns the model's JSON for chat, or the number and width of the returned vectors for an embedding request. Use `result.vectors` when the application needs the actual embeddings. [GLM chat schema](https://developers.cloudflare.com/workers-ai/models/glm-4.7-flash/) · [BGE embedding schema](https://developers.cloudflare.com/workers-ai/models/bge-small-en-v1.5/)

```ruby
class InferenceApp
  def self.call(env)
    headers = { "content-type" => "text/plain" }
    path = env["PATH_INFO"]
    return [404, headers, ["Unknown route"]] unless ["/chat", "/embed"].include?(path)
    return [405, { "allow" => "POST" }, []] unless env["REQUEST_METHOD"] == "POST"
    text = env["rack.input"].read(4097)
    return [400, headers, ["Send some text"]] if text.nil? || text.strip.empty?
    return [413, headers, ["Text exceeds 4096 bytes"]] if text.bytesize > 4096

    ai = Cloudflare::AI.from_env(env, "AI")
    if path == "/embed"
      result = ai.embed("@cf/baai/bge-small-en-v1.5", { "text" => [text] })
      payload = { "count" => result.count, "dimensions" => result.dimensions }
    else
      messages = [{ "role" => "user", "content" => text }]
      payload = ai.run("@cf/zai-org/glm-4.7-flash", { "messages" => messages })
    end
    [200, { "content-type" => "application/json" }, [JSON.generate(payload)]]
  rescue Cloudflare::HostError, Cloudflare::ProtocolError
    [502, { "content-type" => "text/plain" }, ["Inference failed"]]
  end
end

Rackup::Handler::CloudflareWorker.run(InferenceApp)
```

With the live binding enabled, these requests invoke the named models. Use the local URL printed by `cf dev`.

```sh
curl -sS --data-binary 'Explain Rack in a sentence.' http://127.0.0.1:8787/chat
curl -sS --data-binary 'Ruby on Workers' http://127.0.0.1:8787/embed
```

A blank body should return 400 before inference. The BGE request should return one 384-dimensional vector summarized as `{"count":1,"dimensions":384}`. For a `Cloudflare::BindingError`, check the binding name and type in both configs and rebuild. A `Cloudflare::HostError` means the host rejected the call: check account access, the model ID and its input schema. A `Cloudflare::ProtocolError` can indicate that a typed helper received an unexpected result shape.
