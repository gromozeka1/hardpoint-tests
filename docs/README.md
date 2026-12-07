# HardPoint test suite

This repository contains the end-to-end browser and API tests for the HardPoint
product-management application. The .NET 10 solution uses Reqnroll (Gherkin), MSTest, and
Microsoft Playwright; it is a test suite only and does not contain the framework or SUT source.

## Repositories

| Repository | Role |
|---|---|
| [gromozeka1/hardpoint-tests](https://github.com/gromozeka1/hardpoint-tests) | This test suite, published from `/docs` as the code wiki |
| [gromozeka1/sut-hardpoint](https://github.com/gromozeka1/sut-hardpoint) | ASP.NET Core WebApp and ProductAPI built and published as the SUT images |
| [gromozeka1/playwright-dotnet-mstest-reqnroll](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll) | Source of the `HardPoint.Testing` NuGet package |

## Architecture

`TestAutomation.slnx` contains one project, `Tests/`:

- `Features/` — Reqnroll scenarios for UI, API, OpenAPI contract, and accessibility coverage.
- `Steps/` — reusable step definitions.
- `Pages/` — Playwright page objects built on `HardPoint.Testing.Driver.BasePage`.
- `Hooks/` and `Support/` — lifecycle hooks, SUT availability checks, API helpers, cleanup, and
  per-scenario product names.
- `Models/` — local POCO mirrors of ProductAPI contracts; the suite has no compile-time reference
  to either SUT service.

The suite communicates with the published SUT over HTTP:

- WebApp: `http://localhost:5168`
- ProductAPI: `http://localhost:5044/api/`

`Tests/Tests.csproj` consumes `HardPoint.Testing` from nuget.org. Central package versions,
including `HardPointTestingVersion`, are managed in `Directory.Packages.props`. For framework
development, `-p:UseLocalFramework=true` swaps the package for a project reference to the sibling
framework checkout.

The SUT is not built in this repository. Docker Compose starts `gromozeka1/hardpoint-webapp` and
`gromozeka1/hardpoint-productapi`; `SUT_TAG` selects the image release and
`docker-compose.pinned.yml` fixes CI to exact image digests.

## Run locally

Prerequisites are the .NET 10 SDK, Docker with Compose v2, and PowerShell (`pwsh`).

```sh
docker compose up -d
dotnet build TestAutomation.slnx
pwsh Tests/bin/Debug/net10.0/playwright.ps1 install chromium
dotnet test Tests/Tests.csproj
```

Common variants:

```sh
TEST_Headless=true dotnet test Tests/Tests.csproj
dotnet test Tests/Tests.csproj -p:UseLocalFramework=true
dotnet test Tests/Tests.csproj --list-tests
docker compose -f docker-compose.yml -f docker-compose.pinned.yml up -d
docker compose down
```

Install Chromium after the first build and whenever the Playwright package changes. Run the pinned
Compose overlay when reproducing CI's images. `docker compose down` preserves the
`productapi-data` volume.

Reqnroll exposes scenarios to MSTest by title, so `dotnet test --filter` matches title substrings
rather than `@ui` or `@api` tags. Use filters only for local debugging and inspect
`--list-tests` first.

## Configuration

`Tests/appsettings.json` is the local headed configuration, while
`Tests/appsettings.CI.json` supplies the headless CI settings. The framework selects the CI file
when `CI` is `true`.

| Setting | Purpose |
|---|---|
| `applicationUrl` | WebApp URL, normally `http://localhost:5168` |
| `apiOptions.BaseURL` | ProductAPI base URL, normally `http://localhost:5044/api/` |
| `enforceScenarioTags` | Requires one `@ui`/`@api` tag and at least one environment tag |
| `outputDirectory` | Artifact root; an empty value uses the test output directory |

Override existing keys with `TEST_<Setting>` environment variables, for example
`TEST_Headless=true`, `TEST_ApplicationUrl=http://host:5168`, or
`TEST_apiOptions__BaseURL=http://host:5044/api/`. Nested settings support
`__`-separated paths; collection values are comma-separated.

## Test artifacts

Runs can produce the following under the test output directory:

- `TestReports.html` — the Extent HTML report.
- `screenshots/` — screenshots captured for report steps and failures.
- `traces/` — Playwright traces for failed UI scenarios.
- `sut-*.har` — one HTTP archive per browser context.

Do not commit generated reports, screenshots, traces, HAR files, `bin/`, or `obj/`.

## Further reading

- [Repository README](https://github.com/gromozeka1/hardpoint-tests/blob/main/README.md) — detailed
  commands, SUT setup, contract checks, accessibility checks, and CI behavior.
- [Architecture](https://github.com/gromozeka1/hardpoint-tests/blob/main/ARCHITECTURE.md) — module
  boundaries, dependency direction, lifecycle, parallelism, and authoring conventions.
