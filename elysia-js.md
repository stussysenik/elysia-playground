date: 03-13-2025

# Learning session

### Starting a hot reloading server
1. `bun --watch run src/index.ts` -- automatically restart your server whenever you make changes to files
2. `bun --hot run src/index.ts` -- automatically reload your server when you make changes to files

### Elysia (Getting Started)
1. `bun i elysia` -- install the Elysia framework
2. `bun i @types/elysia` -- install the types for Elysia

--> but I found that automatic browser reload isn't supported... thus to get a true client side reloading

## Type System
Elysia's Type System is fine-tuned to infer code into types automatically (providing type-safety at both runtime and compile time), ex. code:

## Elysia.t
a schema builder to validate types and values at both runtime and compile-time to create a single source of truth for your API's types.

```
import { Elysia, t } from 'elysia'

new Elysia()
    .get('/user/:id', ({ params: { id } }) => id, {
        params: t.Object({
            id: t.Numeric()
        })
    })
    .listen(3000)
```

## Standard
Elysia adopts standards by deafult like OpenAPI, and WinterCG. Because Elysia adopts OpenAPI by default, generating documentation with Swagger is as eas as adding a one-liner:
```
import { Elysia, t } from 'elysia'
import { swagger } from '@elysiajs/swagger'

new Elysia()
    .use(swagger())
    .get('/user/:id', ({ params: { id } }) => id, {
        params: t.Object({
            id: t.Number()
        })
    })
    .listen(3000)
```

## Eden
- Elysia's client library "Eden"
```import { Elysia, t } from 'elysia'
import { swagger } from '@elysiajs/swagger'

const app = new Elysia()
    .use(swagger())
    .get('/user/:id', ({ params: { id } }) => id, {
        params: t.Object({
            id: t.Number()
        })
    })
    .listen(3000)

export type App = typeof app
```

and on client side:
```
// client.ts
import { treaty } from '@elysiajs/eden'
import type { App } from './server'

const app = treaty<App>('localhost:3000')

// Get data from /user/617
const { data } = await app.user({ id: 617 }).get()

console.log(data)
```

every Elysia instance is a component. A component is a plugin that could plug into other instances. It could be a router, a store, or anything else...

This is a common pattern in modern web frameworks, often referred to as "middleware" or "plugin" architecture. It allows for more modular, reusable, and testable code. In other words, you might have one component that handles user authentication, another that handles database operations, and another that handles API routes.
--> you could then compose these together to form your complete application.

Some other common patterns:
1. MVC (Model, View, Controller)
- Model: The kitchen where data is prepared and business logic happens
- View: The dining area that customers see (the UI)
- Controller: The waiters who take requests and coordinate between kitchen and customers
Frameworks like Ruby on Rails, Laravel

2. Middleware
Like security checkpoints at an airport. Before reaching your destination (route handler), requests pass through various checkpoints that can:
- Authenticate users
- Log requests
- Handle errors
- Modify requests or responses
Express.js popularized this pattern in JavaScript.

3. Declarative Routing
modern frameworks provide clean ways to define routes
```
// Express.js
app.get('/users/:id', getUserById);

// React Router
<Route path="/users/:id" component={UserProfile} />
```

4. State Management
for handling application data, especially in complex UIs
- Centralized stores: Redux, Vuex, Zustand
- Context systems: React Context, Vue provide/inject
- Signals/Reactive state: Solid.js, Vue reactivity, Angular signals

5. Server-side Rendering (SSR) vs CLient-Side Rendering (CSR)
SSR: Pages are rendered on the server (Next.js, Nuxt.js)
CSR: Pages are rendered in the browser (traditional React/Vue apps)
Static Site Generation (SSG): Pages are pre-rendered at build time (Gatsby, Astro)
Islands Architecture: Static content with interactive islands (Astro)

6. API Patterns
- REST: Structured around resources and HTTP methods
- GraphQL: Query language allowing clients to request exactly what they need
- tRPC: End-to-end typesafe APIs without schemas or code generation

7. Hooks Pattern
made popular by React, hooks let you "hook into" framework features
```
// React hooks example
function ProfilePage() {
  const [user, setUser] = useState(null);
  useEffect(() => {
    fetchUser().then(data => setUser(data));
  }, []);
  
  return <div>{user ? user.name : 'Loading...'}</div>;
}
```
8. JAMstack
JavaScript + APIs + Markup: A modern architecture focusing on pre-rendered content served from CDNs and enhanced with JavaScript and APIs.

9. Serverless
Building apps without managing servers - your code runs on-demand in the cloud (Vercel, Netlify, AWS Lambda).
These patterns aren't mutually exclusive - modern frameworks often combine several of them to provide powerful, flexible development experiences.

best practices of Elysia.js - https://elysiajs.com/essential/best-practice.html#controller

learn: onlook, react cosmos, storybook