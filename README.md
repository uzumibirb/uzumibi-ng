# Uzumibi NG

Uzumibi NG is the home for AI agent skills and tools for building Ruby applications on the Cloudflare stack. These applications use Rack to handle HTTP requests and run PicoRuby as WebAssembly (Wasm) on Cloudflare Workers.

To start a Rack application on this stack, use the [picoruby-rack project template](https://github.com/uzumibirb/picoruby-rack).

Uzumibi NG is a new generation of Uzumibi. The [original Uzumibi](https://github.com/uzumibirb/uzumibi) was a Ruby web framework and project generator built on mruby/edge.

## Skills

- [Set up a PicoRuby Rack Worker](skills/setup-picoruby-worker/SKILL.md) covers project creation, local verification with the Cloudflare CLI, and optional Sinatra routes and Rack session stores.

### Install and use the skill

From the root of the project where you use Claude Code or Codex, run this command to install the skill for both agents. To install it for just one, pass only `claude-code` or `codex` after `--agent`.

```sh
npx skills add uzumibirb/uzumibi-ng --skill setup-picoruby-worker --agent claude-code codex -y
```

To install the skill from the `v0.1.1` release, use the tagged repository name.

```sh
npx skills add uzumibirb/uzumibi-ng@v0.1.1 --skill setup-picoruby-worker --agent claude-code codex -y
```

Open your agent in the same project and enter the corresponding prompt.

| Agent | Example prompt |
| --- | --- |
| Claude Code | `/setup-picoruby-worker Create a PicoRuby Rack Worker named my-worker and verify it locally.` |
| Codex | `$setup-picoruby-worker Create a PicoRuby Rack Worker named my-worker and verify it locally.` |

## License

[MIT License](LICENSE)
