# maw-www

The personal website at mikeandwan.us: an ASP.NET Core (.NET 11) Razor Pages site
with a blog, tools pages, WebGL demos and small SolidJS apps.

## Layout

| path | what |
| ---- | ---- |
| `src/MawWww/` | the site - `Program.cs`, `Pages/`, frontend assets (`assets/` -> `wwwroot/`) |
| `src/MawWww.Blog/`, `src/MawWww.Captcha/`, `src/MawWww.Email/` | libraries the site composes |
| `src/solid-*/`, `src/webgl-*/` | standalone mini-apps, each with its own `package.json` |
| `src/db-postgres/` | database schema |
| `deploy/` | ansible playbooks - see `deploy/README.md` |
| `tools/` | dev database helpers; `www-dev-start.sh` runs the site with the dev env file; `update_all.py` bumps and builds every client app and the nuget packages |

## Commands

- build: `dotnet build maw-www.slnx`
- no automated tests: verify with a build, then a throwaway run of the affected pages
- frontend assets for the site: `dotnet build` runs them; `bun run build` in `src/MawWww/`
  (Tailwind, svgo, Vite) rebuilds just those. Use bun for installs and scripts here, not npm.
- run the site: `./www-dev-start.sh` from `tools/` (its paths are relative).  For a throwaway run without TLS or the dev env
  file (sign-in won't work), in `src/MawWww/`:
  `ASPNETCORE_ENVIRONMENT=Development Kestrel__Certificates__Default__Path= Kestrel__Endpoints__Https__Url=http://localhost:8099 Auth0__Domain=example.invalid Auth0__ClientId=x Auth0__ClientSecret=x dotnet run --no-build`
- `dotnet build` also builds every `src/solid-*`/`src/webgl-*` app into `wwwroot/js/<app>`
  (`BuildClientApps` in `MawWww.csproj`); `-p:ClientAppDev=true` bundles Solid's dev builds
  so its diagnostics reach the browser console
- deploy: `./deploy.sh` from `deploy/` - prompts for deploy or pg-upgrade, then the
  environment; see `deploy/README.md`

## Conventions

- `TreatWarningsAsErrors` and nullable are on (`Directory.Build.props`); package
  versions live only in `Directory.Packages.props`.
- Each library registers itself through an `AddXxx()` extension on
  `IServiceCollection` (`AddBlogServices`, `AddCaptchaFeature`, `AddEmailServices`),
  composed in `Program.cs`. Follow that pattern for new libraries.
- Captcha is picked by feature flags in `appsettings.json` `FeatureManagement`:
  `RecaptchaUseCloudflare` (Turnstile, on) or `RecaptchaUseGoogle` (reCAPTCHA, off).
  See `MawWww.Captcha/CaptchaFeature.cs`.

## Gotchas

- The Solid apps are on Solid 2. Read `node_modules/solid-js/CHEATSHEET.md` (and its
  `skills/`) before editing, rather than relying on 1.x habits. A setter only lands at the
  next flush, so never read a signal or store back straight after writing it.
- The Google Maps key only accepts the site's own referrers, so the maps app can't load
  maps from a vite dev port. Test its logic against a stubbed `google.maps`.

## Hosting

In production the site is reached only through the maw-gateway nginx reverse proxy
(configured outside this repo). There is no CDN or caching proxy - Cloudflare is
used only for Turnstile. So `Cache-Control` and compression changes affect browsers
and nginx only; if a change depends on the gateway's own caching or gzip, ask
rather than assume.
