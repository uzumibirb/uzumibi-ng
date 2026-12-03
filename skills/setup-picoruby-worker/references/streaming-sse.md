# Streaming and server-sent events

An ordinary Rack response such as `[200, headers, ["first", "second"]]` is buffered. Setting `text/event-stream` changes its media type; incremental delivery also needs a stream handed to the Worker host. Choose the producer first.

| Producer | Rack handoff |
| --- | --- |
| Workers AI produces SSE and the client consumes it unchanged | Assign the AI stream descriptor to `env["cloudflare.hijack"]`. The JS host forwards bytes and the Ruby VM can close at handoff. |
| Ruby produces progress events or transforms an upstream stream | Assign a finished `Cloudflare::CustomReadableStream`. The VM stays alive while the writer produces bytes. |

For both, return a valid Rack triple with an empty body, preserve the event-stream headers, and let the host handle framing and length. Middleware that replaces the response must clear `env["cloudflare.hijack"]`. The extension belongs to the Cloudflare adapter. [Rack handoff contract](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/docs/rack-compatibility.md)

For file transfers, keep the object's media type. An R2 download can hand off `object.body` in the same Rack extension after checking that the object and its body exist. For an upload to a configured R2 bucket, `bucket.put(key, env["rack.input"])` transfers the unread request stream directly. Reading the input first consumes it for this purpose. [R2 downloads](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/docs/cloudflare-r2.md#streaming-downloads) · [R2 upload implementation](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/mrblib/worker.rb#L953-L959)

## Forward a Workers AI stream

Configure the binding as described in the [Workers AI guide](workers-ai.md). Use this standalone `app.rb` for a POST endpoint with a plain-text request body.

```ruby
class ChatStream
  def self.call(env)
    return [404, {}, []] unless env["PATH_INFO"] == "/chat"
    return [405, { "allow" => "POST" }, []] unless env["REQUEST_METHOD"] == "POST"
    prompt = env["rack.input"].read(4097)
    return [400, {}, []] if prompt.nil? || prompt.strip.empty?
    return [413, {}, []] if prompt.bytesize > 4096

    ai = Cloudflare::AI.from_env(env, "AI")
    input = { "messages" => [{ "role" => "user", "content" => prompt }], "stream" => true }
    env["cloudflare.hijack"] = ai.run("@cf/zai-org/glm-4.7-flash", input)
    [200, { "content-type" => "text/event-stream", "cache-control" => "no-cache" }, []]
  rescue Cloudflare::HostError
    [502, { "content-type" => "text/plain" }, ["Could not start inference"]]
  end
end

Rackup::Handler::CloudflareWorker.run(ChatStream)
```

```sh
curl -iN --data-binary 'Explain Rack in a sentence.' http://127.0.0.1:8787/chat
```

With a live binding this consumes Workers AI quota. With a test double, return a JS `ReadableStream` from its `run` method. Emit one SSE event, wait until the client reads it, then release the final event. This detects accidental buffering even when the concatenated bytes look correct. Client cancellation propagates to the host stream. A failed inference call before handoff can produce a 502. After headers are sent, an upstream failure can terminate the stream. [Upstream incremental-delivery test](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/spike/test/stream-workerd.mjs)

## Produce SSE events in Ruby

This example uses the starter's built-in `Cloudflare::CustomReadableStream` and needs no AI binding. In `app.rb`, write each event as a UTF-8 string ending in a blank line. Encoding the payload as JSON keeps embedded newlines inside the data field.

```ruby
class ProgressStream
  def self.call(env)
    return [404, {}, []] unless env["PATH_INFO"] == "/events"
    return [405, { "allow" => "GET" }, []] unless env["REQUEST_METHOD"] == "GET"

    stream = Cloudflare::CustomReadableStream.new do |writer|
      ["started", "finished"].each do |state|
        writer.write("event: progress\ndata: #{JSON.generate({ "state" => state })}\n\n")
      end
    end
    stream.on_error { |_error| "event: failure\ndata: {}\n\n" }
    env["cloudflare.hijack"] = stream.finish
    [200, { "content-type" => "text/event-stream", "cache-control" => "no-cache" }, []]
  end
end

Rackup::Handler::CloudflareWorker.run(ProgressStream)
```

`curl -iN http://127.0.0.1:8787/events` should show two `progress` events. `finish` schedules the producer. Each `write` waits for downstream demand and returning from the block closes the stream. `on_error` formats a producer failure as an SSE event while the client is still connected. To transform AI output in Ruby, read its descriptor inside the producer with `source.read_partial(16_384)` until it returns `nil`. Preserve partial UTF-8 sequences and incomplete SSE records across reads. [Ruby producer and AI proxy example](https://github.com/udzura/picoruby-cloudflare-worker-wasm/blob/0.11.0/spike/test/ai_proxy_stream_app.rb)

## Consume SSE in a browser

- **GET progress feed.** Use `new EventSource("/events")` and listen with `addEventListener("progress", ...)`. Parse each event's `data` as JSON. Call `close()` when the app reports `finished` to avoid reconnecting to the completed example.
- **POST chat.** Use `fetch` with the prompt body and an `AbortController`. Check the status and content type before reading `response.body`. Use an incremental UTF-8 decoder and SSE parser: a network chunk may end within a character or an event, and one chunk may contain several events. Join an event's `data:` lines, handle the model's end marker (such as `[DONE]`) before JSON parsing, and read the model-specific delta. For GLM, visible text is in `choices[0].delta.content`; reasoning and usage can arrive separately. Abort the request when the user stops generation. [GLM browser example](https://github.com/udzura/picoruby-cloudflare-worker-wasm/tree/0.11.0/examples/ai-stream/public) · [SSE wire format](https://html.spec.whatwg.org/multipage/server-sent-events.html#event-stream-interpretation)
