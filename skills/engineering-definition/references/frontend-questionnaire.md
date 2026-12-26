# Frontend engineering questionnaire

Evaluate these topics for each selected frontend application. Inspect active routes, build entry points, imports, configuration, and representative features before deciding what to ask.

## Everything must be clear and answered.

- **Environment** — What framework, language, runtime, and build system are active? Which packages and directories are authoritative? Which apps exist, what rendering modes does each use, and which browsers and devices are supported?
- **Architecture** — How is code grouped by feature, route, layer, or component? Where do routes, features, shared components, hooks, services, utilities, and types belong? Which dependency directions, current patterns, and legacy boundaries apply?
- **Components** — What differentiates pages, layouts, features, shared components, and primitives? When does a component stay local, become reusable, or split? What API rules govern controlled and uncontrolled components, compound components, context, render props, and hooks? Which patterns should be avoided?
- **State ownership** — How is ownership divided among local, URL, shared client, and remote state? Which tools apply where? How are derived values, duplicated or synchronized state, and persistence handled?
- **Data fetching** — Where does fetching happen and which modules may call API clients? Which mechanisms govern caching, invalidation, pagination, refetching, deduplication, and optimistic updates? How are contracts represented and when are external responses validated at runtime?
- **Forms and input** — Which form and validation systems are used and where does validation run? How are server errors and pending, successful, failed, or repeated submissions represented? How are complex or multi-step forms structured?
- **Routing and navigation** — How are routes and parameters organized, typed, and validated? Where do loading and access checks belong? How are redirects, missing routes, deep links, and navigation state handled?
- **Styling implementation** — Which styling systems are used and where are themes, tokens, and shared styles declared? How are responsive variants, dark mode, and one-off styles implemented? Which patterns are prohibited?
- **Accessibility implementation** — What explicit target applies? Ask if it is unclear. How do existing mechanisms implement semantics, keyboard interaction, focus, labels, descriptions, validation messages, announcements, and reduced motion?
- **Performance** — What measured requirements or bundle limits exist? How are rerenders and expensive computations investigated? When are memoization, lazy loading, splitting, prefetching, and virtualization used? How are large lists and media handled, and which optimizations require measurement?
- **Security boundaries** — How is user-controlled content rendered? How are tokens and sensitive client data handled? Which checks require server enforcement? How are redirects and external URLs validated and which sensitive patterns must future code follow?
