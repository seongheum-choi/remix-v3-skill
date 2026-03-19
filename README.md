# Remix V3 Skill for Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that teaches Claude the [Remix V3](https://github.com/remix-run/remix) framework patterns.

When active, Claude generates code following Remix V3 conventions instead of defaulting to React patterns.

## What is Remix V3?

Remix V3 is a **completely new web framework** — NOT React Router v7. It replaces React with a Preact-fork-based Handle component model featuring:

- **Two-phase components**: `(handle: Handle) => (props) => VNode` (setup runs once, render runs on every update)
- **Explicit updates**: `handle.update()` instead of automatic re-renders
- **Mixin system**: `mix={[on(), css(), ref(), link()]}` for composable behavior
- **Frames**: Server-rendered content streaming with client-side reload
- **Web Standards**: Built on Fetch API, Request/Response, Web Crypto, Streams

## Installation

Copy `remix-v3.md` to your project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
curl -o .claude/skills/remix-v3.md https://raw.githubusercontent.com/seongheum-choi/remix-v3-skill/main/remix-v3.md
```

Or clone and symlink:

```bash
git clone https://github.com/seongheum-choi/remix-v3-skill.git
ln -s $(pwd)/remix-v3-skill/remix-v3.md .claude/skills/remix-v3.md
```

## Usage

The skill triggers automatically when Claude detects a `remix@3` dependency. You can also invoke it manually:

```
/remix
```

## Coverage

| Section | Topics |
|---------|--------|
| Core Rules | No React, Handle pattern, explicit updates |
| Component Model | Setup/render phases, Handle API, setup props |
| Mixins | `on`, `css`, `ref`, `link`, `keysEvents`, `pressEvents`, animations, `createMixin` |
| State & Data | Closure state, derived values, controlled/uncontrolled inputs, data loading |
| Routing & Middleware | fetch-router, route maps, RequestContext, 8 built-in middleware, response utilities |
| Navigation | `navigate()`, `link()` mixin, Navigation API integration |
| Frames | Server streaming, blocking/non-blocking, reload, nested frames |
| Animation | Spring physics (`smooth`/`snappy`/`bouncy`), CSS transitions, WAAPI |
| SSR & Hydration | `renderToStream`, `clientEntry`, selective hydration, `run()` |
| Testing | `createRoot` + `flush()`, async testing |
| Session & Auth | Cookies, session storage backends, auth patterns |

## Source

Content derived from the [Remix V3 source code](https://github.com/remix-run/remix) and official documentation.

## License

MIT
