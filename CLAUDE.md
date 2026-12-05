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
| `tools/` | dev database helpers |

## Commands

- build: `dotnet build maw-www.slnx`
- frontend assets for the site: `bun run build` in `src/MawWww/` (Tailwind, svgo,
  Vite). Use bun for installs and scripts here, not npm.

## Conventions

- `TreatWarningsAsErrors` and nullable are on (`Directory.Build.props`); package
  versions live only in `Directory.Packages.props`.
- Each library registers itself through an `AddXxx()` extension on
  `IServiceCollection` (`AddBlogServices`, `AddCaptchaFeature`, `AddEmailServices`),
  composed in `Program.cs`. Follow that pattern for new libraries.
- Captcha is picked by feature flags in `appsettings.json` `FeatureManagement`:
  `RecaptchaUseCloudflare` (Turnstile, on) or `RecaptchaUseGoogle` (reCAPTCHA, off).
  See `MawWww.Captcha/CaptchaFeature.cs`.

## Hosting

In production the site is reached only through the maw-gateway nginx reverse proxy
(configured outside this repo). There is no CDN or caching proxy - Cloudflare is
used only for Turnstile. So `Cache-Control` and compression changes affect browsers
and nginx only; if a change depends on the gateway's own caching or gzip, ask
rather than assume.
