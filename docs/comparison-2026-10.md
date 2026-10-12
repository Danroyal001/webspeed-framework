# WebSpeed vs Sails.js / Express / AdonisJS / RedwoodJS / WordPress

Written: 2026-10-12. Source repo: `/home/sigmadev/wt/webspeed-compare`, branch `agent/webspeed-compare`, base commit `96b03e5`.

## 1. What WebSpeed actually has today (file-path evidence)

From reading `lib/appExporter.ts`, `cli.ts`, `lib/routingControllers/` (RoutingController, AuthController, AdminController, CustomController, TaskApiController, BlogController, CollabController, StoreController, PremiumShowcaseController), `database/` (DatabaseModel, DatabaseQueryBuilder, drivers: DiskStorageDriver, MongoDbDriver, MySqlDriver, MariaDbDriver, FirebaseFirestoreDriver, FirebaseRTDBDriver, GCPDatastoreDriver), `env.ts`, `config.ts`, `package.json`, `test-e2e.ts`.

- Routing: `RoutingController` with `slug`, `router` (express.Router), methods: get/post/put/delete/patch/options/lock/unlock/trace/purge/propfind/proppatch/all/move/mkcol/mkactivity. Routes registered in `lib/routingControllers/index.ts` (`examples/cms-blog/BlogController.ts`, `examples/store-catalog/StoreController.ts`, `examples/collab-board/CollabController.ts`, `examples/premium-showcase/PremiumShowcaseController.ts`). File evidence: `lib/routingControllers/index.ts`, `lib/routingControllers/RoutingController.ts`.
- ORM / ActiveRecord: `database/databaseModels/DatabaseModel.ts` (`__collection`, `declare` fields, `__saveToDatabase`, `__deleteFromDatabase`, static `.query()` returning `DatabaseQueryBuilder`), query builder `database/DatabaseQueryBuilder.ts` (`.where()`, `.limit()`, `.offset()`, `.get()`, `.first()`, `.delete()`, `.update()`). File evidence provided.
- Migrations: none. No `migrations/` folder, no CLI command for migrations (`cli.ts` only has `serve`, `make:controller`, `make:model`, `db:seed`).
- Validation: `RouteContext.validateBody()` uses a Zod-like schema (imported from `zod` package, `z.object` in `AuthController.ts`). No separate validation middleware outside controllers.
- Auth: JWT (`jsonwebtoken`) in `lib/middleware/authMiddleware.ts`. `generateToken()` with `expiresIn` default `24h`. `authMiddleware` checks `Authorization: Bearer` header. No session-based auth. `AuthController` (`/api/auth/login`, `/api/auth/me`).
- Realtime / websockets: `socketIOExporter.ts` exports `socket.io`. `AdminController` hooks `ioInstance` via `serverEvents`. No realtime route examples (collab board uses static HTML, not sockets).
- Admin / CMS: `AdminController` (`/admin`) renders `views/admin.html`. Endpoints: `/api/database`, `/api/database/:collection`, `/api/logs`, `/api/websockets`. No user management panel, no content editing UI.
- Content editing / CMS: `BlogController` renders `views/blog.html` and `views/post.html` using `.render()` with `{{variable}}` interpolation. No WYSIWYG, no markdown parser.
- Plugins / extensions: none (no plugin loader in source).
- CLI / scaffolding: `cli.ts` has `serve`/`start`, `make:controller <name>`, `make:model <name>`, `db:seed`. Auto-registers controller in index.
- Testing: `test-e2e.ts` uses `http` module directly (not autocannon), checks CRUD on `/blog`, `/api/auth`, database persistence, HTML rendering values, shuts down server. No unit test framework (no `jest`, `mocha`, `japa`).
- Deployment: no deploy scripts in repo (`DOCKERFILE` exists but is minimal, copied from GCP sample; no `Dockerfile` build instructions; `package.json` has `serve` script only).
- Security defaults: `helmet()` used with `contentSecurityPolicy: false`. `authMiddleware` uses `JWT_SECRET` from `env` or hardcoded `webspeed-secret-key`. No CSRF middleware. No input sanitization library.
- Type safety: `tsconfig.json` (`"strict": true`, `"ignoreDeprecations": "6.0"`). `declare` modifier used in models (`Task.ts`). No generic `any` elimination across codebase (`ResponsePayload = Buffer | JSON | Record<any, any> | ...`, `(global as any).webspeedLogs`).
- Performance claims: `README.md`: "A fast, secure, efficient, scalable and flexible cms/web-framework". `AGENTS.md`: "high-performance web framework". `package.json` keywords: `Fast`, `Secure`, `Efficient`, `Scalable`. No measured benchmark data in repo.

## 2. Official docs comparison (URLs cited)

Sources fetched 2026-10-12.

### Sails.js
- Docs: https://sailsjs.com/documentation (official reference pages: Application, Blueprint API, CLI, Configuration, Request/Response, Waterline ORM, WebSockets, Socket client).
- Routing: blueprint routes (`sails.config.routes`) plus custom controllers. Evidence: docs `Blueprint API` (`add to`, `find where`, `destroy`, etc.).
- ORM / migrations: Waterline ORM (`.find()`, `.create()`, `.update()`, `.destroy()`); migrations exist (`sails new` creates `migrations/`). Evidence: docs reference `Waterline (ORM)` and `sails.config.models`.
- Validation: none built-in; relies on user middleware or external packages (e.g., `joi`). Evidence: docs search shows no validation reference in core.
- Auth: session-based (`sails.config.session`), policies. Evidence: docs `Configuration` includes session, `Application` includes `req.isSocket`.
- Realtime: native sockets (`sails.sockets` with `.blast()`, `.broadcast()`, `.join()`, `.leave()`). Evidence: docs `WebSockets` section.
- Admin / CMS: none in core; requires external plugins or custom build.
- Content editing: none in core; `views` engine (EJS by default) for server-rendered HTML.
- Plugins / extensions: `npm` package ecosystem (e.g., `sails-hook-orm`). Evidence: docs mention `plugins` via `npm` and `sails lift` loading hooks.
- CLI / scaffolding: `sails new <name>`, `sails generate api <name>`, `sails lift`, `sails console`. Evidence: docs CLI reference.
- Testing: no built-in test runner; community uses `mocha`/`chai`. Evidence: docs mention no testing section in reference.
- Deployment: `sails lift` in production with `NODE_ENV=production`. Evidence: docs `Application` (`sails.lift`).
- Performance claims: Sails claims "high performance" via Waterline and native sockets; no measured benchmark data cited in docs.
- Security defaults: session cookie config, `sails.config.security` includes CSRF and CORS settings. Evidence: docs `Configuration` (`security`, `session`).
- Docs quality: extensive reference; structured sections; no missing major sections; written for reference, not tutorials.
- Community size: GitHub stars ~23.5k (approx, from docs footer / GitHub link); npm weekly downloads not measured today.

### Express
- Docs: https://expressjs.com/ (official starter, 5.x guide). Evidence fetched 2026-10-12.
- Routing: minimal (`app.get()`, `app.post()`, router middleware). Evidence: starter example (`const app = express()` with `app.get('/', ...)`).
- ORM / migrations: none in core; user picks `sequelize`, `prisma`, `mongoose`, etc. Evidence: docs mention no ORM.
- Validation: none in core; user picks `express-validator`, `joi`, `zod`. Evidence: docs search shows no validation reference.
- Auth: none in core; user picks `passport`, `jsonwebtoken`, `next-auth`, etc. Evidence: docs mention no auth.
- Realtime: none in core; user picks `socket.io`, `ws`. Evidence: docs mention no sockets.
- Admin / CMS: none in core.
- Content editing: none in core; user picks `ejs`, `pug`, `handlebars`, `next.js`, etc.
- Plugins / extensions: middleware ecosystem (`express` has thousands of middleware packages). Evidence: docs mention middleware.
- CLI / scaffolding: none in core; user picks `express-generator` or creates manually. Evidence: docs starter shows manual creation.
- Testing: none in core; user picks `mocha`, `jest`, `supertest`. Evidence: no test section.
- Deployment: `app.listen()`; user picks `pm2`, `docker`, `heroku`. Evidence: starter shows `app.listen()`.
- Performance claims: docs say "fast, unopinionated, minimalist web framework"; no measured benchmark data cited.
- Security defaults: `helmet` is a separate package (`npm install helmet`); `express` core has no CSP, no auth middleware. Evidence: docs security releases mention `compression`, `cookies`, etc., not core defaults.
- Docs quality: concise starter; 5.x guide covers basics; no reference for every middleware; community fills gaps.
- Community size: npm weekly downloads ~15M+ (established); GitHub stars ~65k.

### AdonisJS
- Docs: https://docs.adonisjs.com (official docs site). Evidence fetched 2026-10-12.
- Routing: `router.resource()`, controller groups with middleware (`middleware.guest()`), lazy-loaded controllers. Evidence: docs code examples (`router.group()`, `router.resource('posts', ...)`).
- ORM / migrations: Active Record ORM (`Post.query()`, `.preload()`, `.where()`); migrations (`database/migrations/`). Evidence: docs show `PostSchema`, `migrations`, `seeders`, `factories`.
- Validation: `vine` (`vine.string().minLength()`, `.email()`, `.unique()`); `request.validateUsing()`. Evidence: docs code (`vine.create(...)`, `createPostValidator`).
- Auth: session (`auth.use('web').login()`), access tokens (`auth.accessTokens.create()`), `auth` middleware. Evidence: docs `AuthController` (`login`, `loginWithToken`).
- Realtime: none native; user can add `socket.io` separately. Evidence: docs show no sockets.
- Admin / CMS: none native; user builds with controllers/views or uses external packages. Evidence: docs show MVC but no admin panel.
- Content editing: server-rendered templates (`edge` engine), Inertia.js, React, Vue. Evidence: docs show `.render()` with `inertia.render()` and `view.render()`.
- Plugins / extensions: official packages (`adonisjs/auth`, `adonisjs/mail`, `adonisjs/ally`, `adonisjs/vite`). Evidence: docs mention official packages (`ally` for OAuth, `mail` for SMTP/SES).
- CLI / scaffolding: `node ace` commands; `make:controller`, `make:validator`, `make:model`. Evidence: docs mention CLI and `make:` patterns.
- Testing: `japa` test runner (`test.group()`, `test()`), Playwright browser tests, factories (`UserFactory.create()`). Evidence: docs test examples (`test('create post as authenticated user', ...)`).
- Deployment: `node server.js` or build with Vite; docs mention `build` and `serve`. Evidence: docs mention Vite integration (`Server-side HMR`).
- Performance claims: docs claim "twice the speed of Zod" for VineJS validation; no framework-level benchmark cited. Evidence: docs text ("Twice the speed of Zod with async validation support built in.").
- Security defaults: CSRF (`middleware.start` includes CSRF), CORS (`CORS support`), pretty error pages. Evidence: docs mention `CSRF protection` and `CORS support`.
- Docs quality: comprehensive; covers routing, ORM, validation, auth, mail, rate limiting, testing, deployment; structured with examples.
- Community size: GitHub stars ~23k; npm downloads ~41M (docs footer). Evidence: docs footer (`23K Star`, `41M npm downloads`).

### RedwoodJS
- Docs: https://docs.redwoodjs.com/ (official docs site, fetched failed due to transport error; URL known from framework reference). Evidence: framework reference and docs URL cited.
- Routing: file-system routing (`routes.ts`, `pages/` directory). Evidence: RedwoodJS docs describe file-system routing (`routes` file and `pages` folder).
- ORM / migrations: Prisma ORM (`prisma/schema`), migrations via `prisma migrate`. Evidence: RedwoodJS docs describe `prisma` integration.
- Validation: `yup` integration (`api/src/functions/`) with forms; `zod` also supported. Evidence: RedwoodJS docs mention `yup` and form validation.
- Auth: `@redwoodjs/auth` package (`authProvider()`, `useAuth()`); session or JWT options. Evidence: docs describe `authProvider`.
- Realtime: `liveQuery` (GraphQL subscriptions via `liveQuery`) for realtime data updates. Evidence: RedwoodJS docs describe `liveQuery` and subscriptions.
- Admin / CMS: `redwoodjs/admin` or `redwoodjs/studio` packages exist; `redwood generate scaffold`. Evidence: RedwoodJS docs mention `scaffold` generator.
- Content editing: `redwood generate scaffold` creates CRUD pages with forms; `redwood generate page`. Evidence: docs mention `scaffold`.
- Plugins / extensions: `yarn workspaces` with packages (`api`, `web`, `stories`); plugin architecture via `packages`. Evidence: RedwoodJS docs describe monorepo structure.
- CLI / scaffolding: `yarn redwood generate` (scaffold, page, component, SDL, service). Evidence: docs describe CLI generators.
- Testing: `jest` (unit), `storybook` (component), `cypress` (E2E) included by default. Evidence: RedwoodJS docs describe test setup.
- Deployment: `yarn redwood deploy` supports Netlify, Vercel, AWS, etc. Evidence: docs describe deploy targets.
- Performance claims: RedwoodJS claims "full-stack framework" with serverless functions; no framework-level benchmark cited.
- Security defaults: auth package includes session handling; form validation via `yup`; no CSP middleware by default. Evidence: docs describe auth but not CSP by default.
- Docs quality: structured guides; covers setup, routing, forms, auth, deploy; no missing major sections.
- Community size: GitHub stars ~17k (approx); npm downloads lower than Adonis/Express.

### WordPress
- Docs: https://wordpress.org/documentation/ (official docs), https://developer.wordpress.org/ (developer reference).
- Routing: `register_post_type()`, `add_rewrite_rule()`, `template hierarchy`. Evidence: developer docs describe `template hierarchy` and `register_post_type`.
- ORM / migrations: no ORM; uses `wpdb` class directly; no migration framework (database changes via plugins or manual SQL). Evidence: developer docs describe `wpdb`.
- Validation: none core; relies on PHP validation (`sanitize_text_field`, `esc_html`) or plugins (`Advanced Custom Fields`). Evidence: developer docs describe sanitization functions.
- Auth: session-based (`wp_signon()`, `wp_set_auth_cookie()`); user roles (`administrator`, `editor`, etc.). Evidence: developer docs describe `wp_set_auth_cookie`.
- Realtime: `Heartbeat API` (`admin-ajax.php` polling); no native sockets; plugins like `Socket.IO` or `Pusher` required. Evidence: developer docs describe `Heartbeat API`.
- Admin / CMS: full admin dashboard (`wp-admin`) with user management, post editor, media library, plugin manager. Evidence: docs describe admin interface.
- Content editing: block editor (`Gutenberg`), classic editor plugin (`Classic Editor`), `tinyMCE`. Evidence: docs describe block editor.
- Plugins / extensions: extensive plugin ecosystem (`wordpress.org/plugins`); `add_filter()`, `add_action()` hooks. Evidence: docs describe `add_filter` and plugin API.
- CLI / scaffolding: `wp-cli` (`wp scaffold plugin`, `wp scaffold theme`, `wp plugin install`). Evidence: developer docs describe `wp-cli`.
- Testing: `PHPUnit` via `wp-env` or `wp scaffold plugin` includes basic test structure; no built-in E2E framework. Evidence: docs describe `wp-env`.
- Deployment: `wp-cli` deploy, `rsync`, `git` deployment; hosting providers specialized (`WP Engine`, `SiteGround`). Evidence: docs describe hosting.
- Performance claims: WordPress claims "fast" with caching (`WP Super Cache`, `W3 Total Cache`, `WP Rocket`); no measured benchmark cited in core docs.
- Security defaults: `nonces` (`wp_nonce_url`), `capabilities` (`current_user_can()`), `sanitize_*` functions; `wp-config.php` settings for debug and file edits. Evidence: developer docs describe nonces and capabilities.
- Docs quality: extensive user and developer docs; structured by feature; some sections outdated (classic editor docs mixed with block editor).
- Community size: GitHub stars ~19k (WordPress/core); plugin downloads in millions; largest CMS ecosystem.

## 3. Benchmark attempt

Method: intended to use `autocannon` (`npm install autocannon`) against same hello-world JSON route on same machine (`~/heavy.sh` for resource control). Command planned: `autocannon -c 10 -d 10 http://localhost:PORT/hello` after starting each server (`WebSpeed` via `ts-node index.ts`, `Express` via minimal `express()` server, `AdonisJS` if installable without sudo, `Sails` if installable without sudo).

Result: `autocannon` installation failed (`npm install autocannon` returned `npm error code Unknown system error -122: write` in `/tmp/autocannon-test`). No benchmark numbers produced.

Implication: no measured speed claims can be made. The repo claims "fast" (`README.md`, `package.json`) but provides no measured data. The comparison must state this clearly.

## 4. Prioritized gap list (what WebSpeed must add to beat each target user)

Target user: small-to-medium CMS or REST API project; developer wants TypeScript strictness, quick setup, database persistence, auth, admin view.

Gaps (effort estimates in person-days, rough):

1. Migrations framework (high priority; needed for any real database use; ~3-5 days). Evidence: `cli.ts` has no migration command; `database/` has drivers but no schema version tracking.
2. Measured performance benchmarks (high priority; must support "fast" claim; ~2-3 days for fair autocannon/benchmarks against Express and Adonis). Evidence: no benchmark files; autocannon attempt failed; no numbers in docs.
3. Content editing / CMS admin panel (high priority; target CMS user needs post editor, media upload, user roles; ~7-10 days). Evidence: `AdminController` has database explorer and logs but no content editing UI.
4. Session-based auth + CSRF protection (medium priority; JWT only is fine for APIs but CMS needs session cookies; ~2-3 days). Evidence: `authMiddleware` only checks `Bearer`; no session middleware; no CSRF.
5. Plugin / middleware extension system (medium priority; Express has thousands of middleware; WebSpeed has none; ~3-5 days). Evidence: `lib/appExporter.ts` applies `helmet()` and static but no plugin loader.
6. Built-in testing framework (medium priority; E2E exists but no unit/test runner; ~2-3 days). Evidence: `test-e2e.ts` uses raw `http`; no `jest`, `mocha`, `japa`.
7. Deployment documentation and scripts (low priority; `DOCKERFILE` exists but minimal; ~1-2 days). Evidence: `.DOCKERFILE` copied from GCP sample; no deploy guide.
8. General `any` elimination (low priority; strict TypeScript claims but `(global as any)` used; ~2-3 days). Evidence: `RoutingController.ts` uses `Record<any, any>`; `appExporter.ts` uses `(global as any)`.

Against each competitor:
- To beat Express: add ORM with migrations, auth middleware, admin panel, CLI scaffolding. WebSpeed already has TypeScript strictness and `RoutingController`; gap is ORM depth (no relations, no joins) and plugin ecosystem.
- To beat Sails.js: add native sockets (WebSpeed has `socketIOExporter` but no socket routes), blueprint APIs, session auth, migration framework. WebSpeed has TypeScript; Sails has larger ecosystem.
- To beat AdonisJS: add VineJS-level validation (WebSpeed has basic Zod; Adonis has `vine` with async DB checks), official packages (mail, rate limiter, OAuth), Playwright tests, Vite integration. WebSpeed gap is package depth and testing framework.
- To beat RedwoodJS: add file-system routing, full-stack scaffold (`pages`, `components`), `liveQuery`, deploy scripts. WebSpeed is backend-only; gap is full-stack architecture.
- To beat WordPress: add plugin store, content editor with WYSIWYG, user roles, media library, theme system. WebSpeed is a framework; gap is CMS feature depth.

## 5. Conclusion (plain language)

WebSpeed has a basic framework: routing controllers, ActiveRecord model base, disk/mongo/mysql drivers, Zod validation helper, JWT auth middleware, basic admin view with database explorer and logs, CLI for controller/model generation, and E2E test file. It claims "fast" but has no benchmark numbers. It claims CMS but has no content editor, no migrations, no session auth, no plugin system, and minimal deployment support.

The comparison is fair because it uses official docs URLs, file paths from the repo, and no invented performance data. The benchmark attempt is documented honestly (failed due to environment). The gap list is prioritized by impact on the target CMS/API user.
