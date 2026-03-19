---
name: remix-v3
description: >
  Remix V3 development guide — Handle component model, fetch-router, middleware,
  Frames, navigation, animation, and project patterns. Use when building web
  applications with Remix V3 (remix@3.x-alpha).
---

# Remix V3 Development Guide

> TRIGGER when: working in a project with `remix@3` dependency, or user asks about Remix V3 patterns.
> DO NOT TRIGGER when: working with React Router v7, Next.js, or other frameworks.

## 1. Core Rules

- Remix V3 is NOT React. It uses a Preact-fork-based Handle component model.
- No React hooks (`useState`, `useEffect`, `useRef`, `useCallback`, `useMemo`)
- Every component follows `(handle: Handle) => (props: Props) => VNode`
- Explicit `handle.update()` required after state mutations (no automatic re-renders)
- Use `_handle: Handle` when handle is unused
- Default export required for route components
- Use `mix={[on('click', handler)]}` mixin syntax for events (NOT the legacy `on={{ click: handler }}` prop syntax from earlier alpha builds)

## 2. Component Model

**Setup/Render two-phase pattern:**

```typescript
function MyComponent(handle: Handle, setup: number) {
  // SETUP (runs once): initialize state, subscriptions, fetchers
  let count = setup;

  // RENDER (runs on every update()): read state, return JSX
  return (props: { label: string }) => (
    <div>{props.label}: {count}</div>
  );
}
```

**Handle API reference:**

| API | Description |
|-----|-------------|
| `handle.update()` | Schedule re-render, returns `Promise<AbortSignal>` |
| `handle.queueTask(fn)` | Run task after next render (DOM ops, data loading) |
| `handle.signal` | AbortSignal, aborted on component disconnect |
| `handle.id` | Stable instance ID for `htmlFor`, `aria-owns` |
| `handle.context.set(values)` | Provide context to descendants |
| `handle.context.get(Component)` | Consume ancestor context |
| `handle.frame` | Closest Frame reference |
| `handle.frames.get(name)` | Look up named Frame |

**Setup prop vs regular props:**
- `setup` prop: passed as the second argument to the setup function. Used for one-time initialization (initial values, config). The caller passes it as `<Counter setup={5} />`.
- Regular props: passed to the render function on every update. Used for values that change over time (e.g., `label`, `disabled`).
- The `setup` value is NOT included in render props — they are separate channels.

**Pure render components (no state):**

```typescript
function StaticInfo(_handle: Handle) {
  return (props: { title: string }) => <h1>{props.title}</h1>;
}
```

## 3. Mixins

**`on(event, handler)` — Event handling:**

```typescript
<button mix={[on('click', (event, signal) => {
  // signal aborted on handler re-entry or node removal
  count++;
  handle.update();
})]}>Click</button>
```

**`css({...})` — Inline styles with pseudo-selectors:**

```typescript
<div mix={[css({
  color: 'white',
  '&:hover': { backgroundColor: 'blue' },
  '@media (max-width: 768px)': { padding: '8px' },
})]}>Content</div>
```

**`ref(callback)` — DOM node access:**

```typescript
<input mix={[ref((node, signal) => {
  inputRef = node;
  // signal aborted when element removed
})]} />
```

**`link(href, options?)` — Client-side navigation:**

```typescript
<button mix={[link('/dashboard', { target: 'main' })]}>
  Go to Dashboard
</button>

// On <a> elements, sets rmx-target, rmx-src, rmx-reset-scroll attributes
<a mix={[link('/about')]}>About</a>
```

**`keysEvents()` — Keyboard event patterns**

**`pressEvents()` — Pointer/touch press events with PressEvent**

**`animateEntrance(config)` / `animateExit(config)` — Enter/exit animations:**

```typescript
<div mix={[
  animateEntrance({ opacity: 0, transform: 'scale(0.9)', ...spring('bouncy') }),
  animateExit({ opacity: 0, ...spring('snappy') }),
]}>Animated content</div>
```

**`animateLayout()` — Layout animation for position/size changes**

**Note:** The `handle` inside `createMixin` is a `MixinHandle` (different from the component `Handle`). It provides `handle.element` (the host element proxy), and lifecycle listeners via `handle.addEventListener('insert' | 'remove' | 'reclaimed', ...)`.

**`createMixin()` — Custom mixin creation:**

```typescript
let dragRelease = createMixin<HTMLElement>((handle) => {
  handle.addEventListener('insert', (event) => { /* setup */ });
  return () => (
    <handle.element mix={[on('pointerdown', ...), on('pointermove', ...), on('pointerup', ...)]} />
  );
});

// Usage
<div mix={[dragRelease(), on('myapp:drag-release', handler)]}>Draggable</div>
```

## 4. State & Data

**Closure-based state (replaces useState):**

```typescript
function Counter(handle: Handle) {
  let count = 0; // declared in setup
  return () => (
    <button mix={[on('click', () => { count++; handle.update(); })]}>
      {count}
    </button>
  );
}
```

**Derive values, don't store them:**

```typescript
// BAD: storing computed value
let completedCount = 0;

// GOOD: derive in render
return () => {
  let completedCount = todos.filter(t => t.completed).length;
  return <div>{completedCount}</div>;
};
```

**Controlled vs uncontrolled inputs:**
- Uncontrolled: only user controls value. Read from `event.currentTarget.value` or `FormData`
- Controlled: programmatic control needed (auto-generated, reset, disabled+changed by other interaction). Use `value=` + `on('input', ...)`
- Decision: "Can anything besides the user's direct interaction change this value?" -> Yes = controlled

**Data loading patterns:**
- Event handler signal: `on('input', async (event, signal) => { fetch(url, { signal }) })`
- `queueTask` for reactive prop-based loading
- Setup scope for initial one-time data load

## 5. Routing & Middleware

**Router setup:**

```typescript
import { createRouter } from 'remix/fetch-router';

const router = createRouter({
  middleware: [logger(), staticFiles('.'), formData(), session(cookie, storage)],
});
```

**Route registration:**

```typescript
// Direct
router.get('/api/users', handler);
router.post('/api/users', handler);

// Route maps
import { route } from 'remix/fetch-router/routes';

const routes = route({
  home: '/',
  blog: { index: '/blog', show: '/blog/:slug' },
});

router.map(routes, {
  actions: {
    home() { return new Response('Home'); },
    blog: { actions: { show({ params }) { return Response.json({ slug: params.slug }); } } },
  },
});
```

**RequestContext API:**

| Property | Description |
|----------|-------------|
| `context.request` | Original Request object |
| `context.url` | Parsed URL |
| `context.method` | HTTP method |
| `context.params` | Route parameters (type-safe) |
| `context.headers` | Request headers |
| `context.get(key)` | Read request-scoped value (e.g., `context.get(Session)`) |
| `context.set(key, value)` | Set request-scoped value |
| `context.formData` | FormData parsed by formData middleware |

**Built-in middleware:**

| Middleware | Import | Description |
|-----------|--------|-------------|
| `logger()` | `remix/logger-middleware` | Request/response logging |
| `staticFiles(dir)` | `remix/static-middleware` | Static file serving (ETag, Range) |
| `formData()` | `remix/form-data-middleware` | FormData parsing and file uploads |
| `session(cookie, storage)` | `remix/session-middleware` | Session management |
| `cors(options)` | `remix/cors-middleware` | CORS handling |
| `csrf()` | `remix/csrf-middleware` | CSRF token validation |
| `methodOverride()` | `remix/method-override-middleware` | PUT/PATCH/DELETE for HTML forms |
| `compression()` | `remix/compression-middleware` | Response compression (Brotli, gzip) |

**Middleware signature:**

```typescript
type Middleware = (context: RequestContext, next: NextFunction) => Response | void | Promise<Response | void>;
type NextFunction = () => Promise<Response>;
```

**Response utilities:**

```typescript
// Web standard — no import needed
Response.json(data);
Response.json(data, { status: 201 });

// Remix packages — import required
import { redirect } from 'remix/response/redirect';
redirect('/login');
redirect('/login', { status: 303 });

// File response (ETag, Range, conditional request support)
import { createFileResponse } from 'remix/response/file';
const response = await createFileResponse(file, request, { cacheControl: 'public, max-age=3600' });
```

**Form handling & validation:**

```typescript
// File uploads
import { parseFormData, type FileUpload } from 'remix/form-data-parser';
const formData = await parseFormData(request, uploadHandler, { maxFileSize: 10 * 1024 * 1024 });

// Built-in schema validation
import { object, string, parse } from 'remix/data-schema';
import { minLength, email } from 'remix/data-schema/checks';
import * as f from 'remix/data-schema/form-data';
const schema = f.object({ email: f.field(string().pipe(email())) });
const result = parse(schema, await request.formData());
```

**URL pattern matching:**

```
:name     — Captures a dynamic segment
*path     — Wildcard (captures multiple segments)
(part)    — Optional segment
?q=value  — Query parameter constraint
```

**Node.js integration:**

```typescript
import { createRequestListener, createRequest, sendResponse } from 'remix/node-fetch-server';
const server = http.createServer(createRequestListener(handler));
```

## 6. Navigation

**`navigate()` — Programmatic navigation:**

```typescript
import { navigate } from 'remix/component';

await navigate('/dashboard');
await navigate('/sidebar', { target: 'sidebar-frame' });
await navigate('/page', { history: 'replace', resetScroll: false });
```

**`link()` mixin — Declarative navigation on any element:**

```typescript
<a mix={[link('/about')]}>About</a>
<button mix={[link('/dashboard', { target: 'main' })]}>Dashboard</button>
```

**Navigation model:**
- `navigate()` and `link()` mixin use the Navigation API to intercept transitions and route them through Frame reloads (SPA-like behavior without a traditional client-side router).
- Links on elements without `rmx-document` attribute are intercepted automatically.
- Add `rmx-document` attribute to `<a>` tags when you explicitly want a full page load.
- For Frame-targeted navigation, use `{ target: 'frame-name' }` to reload a specific named Frame.

## 7. Frames

`<Frame>` renders server content into the page. Frames can stream in after the initial HTML, nest other frames, contain client entries, and be reloaded from the client without a full page navigation.

**Basic usage:**

```typescript
<Frame src="/sidebar" fallback={<div>Loading...</div>} />
<Frame src="/critical-header" /> // blocking, no fallback
<Frame name="cart" src="/cart-summary" /> // named, reloadable
```

**Blocking vs non-blocking:**
- No `fallback` -> blocking: server waits before sending HTML
- With `fallback` -> non-blocking: fallback renders immediately, content streams later

**Reload:**

```typescript
handle.frame.reload(); // reload current frame
await handle.frames.get('cart')?.reload(); // reload named frame
```

**Server resolveFrame:**

```typescript
renderToStream(<App />, {
  frameSrc: request.url,
  async resolveFrame(src, target, context) {
    return fetch(new URL(src, context?.currentFrameSrc ?? request.url)).then(r => r.body);
  },
});
```

**Nested frames:** Frames can contain other frames and client entries. They stream independently. Each frame owns its own region of the DOM and hydrates its client entries independently.

**Frame lifecycle:** render -> boot -> reload -> dispose. When a frame reloads, matching DOM nodes are updated in place, new nodes are inserted, removed nodes are cleaned up. Client entries inside the frame receive updated props from the server while preserving their local component state.

## 8. Animation

**Spring presets:**

| Preset | Bounce | Duration | Character |
|--------|--------|----------|-----------|
| `smooth` | -0.3 | 400ms | Overdamped, no overshoot |
| `snappy` | 0 | 200ms | Critically damped |
| `bouncy` | 0.3 | 300ms | Underdamped, visible bounce |

**CSS transitions:**

```typescript
css({ transition: `width ${spring('bouncy')}` })
css({ transition: spring.transition(['left', 'top'], 'snappy') })
```

**Enter/exit animations:**

```typescript
mix={[
  animateEntrance({ opacity: 0, transform: 'scale(0.9)', ...spring('bouncy') }),
  animateExit({ opacity: 0, ...spring('snappy') }),
]}
```

**Custom spring:**

```typescript
spring({ duration: 500, bounce: 0.3, velocity: 2 })
```

**WAAPI integration:**

```typescript
element.animate(keyframes, { ...spring('bouncy') });
```

**JS iteration for canvas:**

```typescript
for (let t of spring('bouncy')) {
  let x = from + (to - from) * t;
  render(x);
  await nextFrame();
}
```

## 9. SSR & Hydration

**Server rendering:**

```typescript
import { renderToStream } from 'remix/component/server';
let stream = renderToStream(<App />, { resolveFrame, frameSrc: request.url });
return new Response(stream, { headers: { 'Content-Type': 'text/html' } });
```

**Client entries (selective hydration):**

```typescript
export let Counter = clientEntry(
  '/assets/counter.js#Counter', // Module URL + export name for client-side loading
  function Counter(handle: Handle, setup: number) {
    let count = setup;
    return (props: { label: string }) => (
      <div>{props.label}: {count}
        <button mix={[on('click', () => { count++; handle.update(); })]}>+</button>
      </div>
    );
  },
);
```

**Client boot:**

```typescript
import { run } from 'remix/component';
let app = run({
  async loadModule(url, name) { return (await import(url))[name]; },
  async resolveFrame(src, signal, target) {
    let res = await fetch(src, { signal });
    return res.body ?? (await res.text());
  },
});
await app.ready();
```

**Client-only rendering (no SSR):**

```typescript
import { createRoot } from 'remix/component';
const root = createRoot(document.getElementById('root')!);
root.render(<App />);
```

## 10. Testing

**Basic pattern:**

```typescript
let container = document.createElement('div');
let root = createRoot(container);
root.render(<Counter />);
root.flush(); // ensure initial render + event listeners

container.querySelector('button')!.click();
root.flush(); // apply update

expect(container.textContent).toBe('Count: 1');
```

**Async testing:**

```typescript
root.render(<AsyncLoader />);
root.flush();
expect(container.textContent).toBe('Loading...');

await waitForFetch();
root.flush();
expect(container.textContent).toBe('Expected data');
```

**Cleanup:** `root.dispose()`

## 11. Session & Auth

**Cookie & session:**

```typescript
import { createCookie } from 'remix/cookie';
import { createCookieSessionStorage } from 'remix/session/cookie-storage';

const cookie = createCookie('__session', {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'Lax',
  maxAge: 60 * 60 * 24,
  path: '/',
  secrets: ['current-secret', 'old-secret'],
});
const storage = createCookieSessionStorage();
```

**Session API:**

```typescript
const session = await storage.read(cookieValue);

session.get('key');
session.set('key', value);
session.flash('message', 'ok');   // one-time message
session.regenerateId();            // prevent fixation attacks
session.destroy();

const newCookie = await storage.save(session);
```

**Session storage backends:**

```typescript
// Cookie-based (all data in cookie)
import { createCookieSessionStorage } from 'remix/session/cookie-storage';

// File-based
import { createFsSessionStorage } from 'remix/session/fs-storage';

// Memory-based (dev/testing)
import { createMemorySessionStorage } from 'remix/session/memory-storage';

// Redis
import { createRedisSessionStorage } from 'remix/session-storage-redis';

// Memcache
import { createMemcacheSessionStorage } from 'remix/session-storage-memcache';
```

**Error handling pattern:**

```typescript
try {
  const result = await apiCall(accessToken);
  return Response.json({ success: true, data: result });
} catch (error) {
  if (error.status === 401) {
    return redirect('/login');
  }
  return Response.json({ success: false, error: 'Failed' }, { status: 500 });
}
```
