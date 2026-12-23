# Architecture Guidelines

Best practices for designing software architectures, plus AI skills that apply them.

**Read it as a website:** [depuschm.github.io/architecture-guidelines](https://depuschm.github.io/architecture-guidelines/), with search, dark mode and a link to every rule.

The repo is **reference-first**. If a good guideline already exists (an official platform guide, a standard, a well-known book or tutorial), we link to it and adopt it. We only write our own short rules where nothing suitable exists, where sources disagree, or where a choice has to be made. Every rule we write links to a source.

Every source and every rule has a **score from 1 to 10**, and lists are sorted by it, so the most important entries come first. The score bands are:

| Score | Sources | Rules |
| --- | --- | --- |
| 9–10 | Start here | Strongly recommended |
| 6–8 | Recommended | Recommended |
| 1–5 | Further reading | Conditional |

[RANKING.md](RANKING.md) explains the criteria, and [SOURCES.md](SOURCES.md) lists every source in one place, ranked, with the date each was last verified.

Every rule also has a **stable ID**, such as `SEC-3` or `UNITY-STRUCT-2`, so reviews, ADRs and pull requests can cite it. [RULES.md](RULES.md) lists all rules by ID. On the website, `https://depuschm.github.io/architecture-guidelines/RULES/#SEC-3` is a permanent link to a rule, and older links to a rule on a page it has moved from still lead to it. Where a tool can check a rule automatically, the guideline file names it under **How to enforce**.

## Structure

```
general/            Technology-independent guidelines (principles, styles, DDD, APIs, data, security, …)
specific/<platform> One folder per platform or service (games, web, data, messaging, mobile, infrastructure, automation)
specific/_template  Starting point for a new platform folder
skills/             AI skills (Agent Skills format) that apply these guidelines
checklists/         One checklist per area, for pull requests and design reviews (generated)
docs/decisions/     Architecture decision records for this repository
RANKING.md          How sources and rules are scored from 1 to 10
SOURCES.md          Every linked source, ranked (generated from sources.csv)
RULES.md            Every rule by ID (generated)
GLOSSARY.md         Abbreviations and their meanings
sources.csv         Score and last-verified date of every source
rules.csv           Registry of rule IDs, including retired ones (never reused)
.claude-plugin/     Makes this repo installable as a Claude Code plugin and marketplace
scripts/            Repository checks (citations, scores, IDs, source freshness) and tooling
zensical.toml       The website's name, addresses and logo; scripts/build_site.py builds it
```

## General guidelines

| Topic | What it covers |
| --- | --- |
| [Principles](general/principles.md) | Modularity, SOLID, simple design, technical debt, Conway's law |
| [Architecture styles](general/architecture-styles.md) | Monolith vs. microservices, hexagonal/clean, event-driven, CQRS, migration |
| [Domain-driven design](general/domain-driven-design.md) | Ubiquitous language, bounded contexts, aggregates, context maps |
| [Decisions (ADRs)](general/decisions.md) | Recording and governing architecture decisions |
| [Documentation](general/documentation.md) | C4 model, arc42, docs-as-code, diagrams as code |
| [Quality attributes](general/quality-attributes.md) | Quality models, trade-offs, fitness functions, evaluation |
| [API design](general/api-design.md) | Style guides, contracts, errors, idempotency, compatibility |
| [Data](general/data.md) | Data ownership, consistency, sagas, outbox, schema evolution |
| [Operations & reliability](general/operations-reliability.md) | Twelve-factor, Well-Architected, SLOs, resilience, observability |
| [Security](general/security.md) | Threat modelling, least privilege, secrets, supply chain |
| [Authentication & sessions](general/authentication.md) | Identity providers, OAuth 2.0 and OpenID Connect, sessions, passwords, MFA, passkeys, recovery |
| [Privacy & personal data](general/privacy.md) | Data inventory, minimisation, defaults and consent, retention, erasure, DPIAs, breaches (GDPR) |
| [Testing & delivery](general/testing-delivery.md) | Test strategy, architecture tests, contract tests, CD, DORA |
| [Versioning & releases](general/releases.md) | SemVer, immutable releases, release automation, changelogs, deprecation |
| [Repositories & monorepos](general/repositories.md) | Monorepo or polyrepo, module boundaries, code ownership, branch protection |
| [Localization](general/localization.md) | Strings outside code, plurals, UTF-8, locale formats, time zones, layout for translation |
| [Accessibility](general/accessibility.md) | WCAG 2.2 AA everywhere, the European Accessibility Act and US law, design systems, testing with assistive technologies, no overlays |
| [AI systems](general/ai-systems.md) | LLM and agent architectures, evals, LLM security |
| [Reading list](general/reading-list.md) | Books and complete tutorials |

## Specific guidelines

| Area | Platform | Main adopted guide |
| --- | --- | --- |
| Games | [Game development](specific/gamedev/README.md) | [Game Programming Patterns](https://gameprogrammingpatterns.com/contents.html) and [Fast-Paced Multiplayer](https://www.gabrielgambetta.com/client-server-game-architecture.html) |
| Games | [Unity](specific/unity/README.md) | [Unity best practice guides and e-books](https://docs.unity3d.com/Manual/best-practice-guides.html) |
| Games | [Godot](specific/godot/README.md) | [Godot best practices](https://docs.godotengine.org/en/stable/tutorials/best_practices/index.html) |
| Games | [Unreal Engine](specific/unreal/README.md) | [Gameplay Framework](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-in-unreal-engine) and [Epic C++ Coding Standard](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine) |
| Games | [GameMaker](specific/gamemaker/README.md) | [GameMaker Manual](https://manual.gamemaker.io/lts/en/Content.htm) and [Best Practices When Programming](https://manual.gamemaker.io/lts/en/Additional_Information/Best_Practices_When_Programming.htm) |
| Games | [Steam and PC games](specific/steam/README.md) | [Steamworks Documentation](https://partner.steamgames.com/doc/home) and [Steam Deck and Steam Machine Compatibility Review](https://partner.steamgames.com/doc/steamhardware/compat) |
| Games | [Game servers and online services](specific/game-servers/README.md) | [Agones documentation](https://agones.dev/site/docs/) and [Amazon GameLift Servers Hosting Guide](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-intro.html) |
| Games | [Web games](specific/web-games/README.md) | [Unity Manual: Web](https://docs.unity3d.com/Manual/webgl.html) and [Godot: Exporting for the Web](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html) |
| Games | [Graphics and GPU rendering](specific/graphics/README.md) | [Arm GPU Best Practices](https://documentation-service.arm.com/static/67a62b17091bfc3e0a947695), [Adreno best practices](https://docs.qualcomm.com/doc/80-78185-2/topic/mobile_best_practices.html) and [WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) |
| Games | [Mobile games](specific/mobile-games/README.md) | [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) and [Google Play Developer Policy Center](https://play.google/developer-content-policy/) |
| Web and back end | [Web front end](specific/web/README.md) | [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) and [Core Web Vitals](https://web.dev/articles/top-cwv) |
| Web and back end | [React](specific/react/README.md) | [react.dev Learn](https://react.dev/learn) |
| Web and back end | [Next.js](specific/nextjs/README.md) | [Next.js Docs: App Router](https://nextjs.org/docs/app) |
| Web and back end | [Vue](specific/vue/README.md) | [Vue.js guide](https://vuejs.org/guide/introduction.html) and [Nuxt docs](https://nuxt.com/docs/4.x/getting-started/introduction) |
| Web and back end | [Svelte and SvelteKit](specific/svelte/README.md) | [Svelte docs](https://svelte.dev/docs/svelte/overview) and [SvelteKit docs](https://svelte.dev/docs/kit/introduction) |
| Web and back end | [Angular](specific/angular/README.md) | [Angular documentation](https://angular.dev/overview), [style guide](https://angular.dev/style-guide) and [Security](https://angular.dev/best-practices/security) |
| Web and back end | [Astro](specific/astro/README.md) | [Astro Docs](https://docs.astro.build/en/getting-started/) |
| Web and back end | [TypeScript](specific/typescript/README.md) | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) and [TSConfig Reference](https://www.typescriptlang.org/tsconfig/) |
| Web and back end | [Node.js](specific/nodejs/README.md) | [Don't Block the Event Loop](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop) and [Security Best Practices](https://nodejs.org/learn/getting-started/security-best-practices) |
| Web and back end | [Python](specific/python/README.md) | [Python Packaging User Guide](https://packaging.python.org/en/latest/) and [Django deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/) |
| Web and back end | [Go](specific/go/README.md) | [Go Style](https://google.github.io/styleguide/go/) (Google) and [Security Best Practices for Go Developers](https://go.dev/doc/security/best-practices) |
| Web and back end | [.NET / ASP.NET Core](specific/dotnet/README.md) | [.NET Architecture Guides](https://learn.microsoft.com/en-us/dotnet/architecture/) |
| Web and back end | [Java and Spring Boot](specific/spring-boot/README.md) | [Spring Boot reference](https://docs.spring.io/spring-boot/reference/index.html) and [Spring Security reference](https://docs.spring.io/spring-security/reference/index.html) |
| Web and back end | [PHP and Laravel](specific/laravel/README.md) | [Laravel documentation](https://laravel.com/php/docs) and [Deployment](https://laravel.com/php/docs/deployment) |
| Web and back end | [GraphQL](specific/graphql/README.md) | [Learn GraphQL](https://graphql.org/learn/) and [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) |
| Data | [PostgreSQL](specific/postgres/README.md) | [PostgreSQL documentation](https://www.postgresql.org/docs/current/) and [Don't Do This](https://wiki.postgresql.org/wiki/Don%27t_Do_This) |
| Data | [MongoDB](specific/mongodb/README.md) | [MongoDB Database Manual](https://www.mongodb.com/docs/manual/), [Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) and [Atlas Architecture Center](https://www.mongodb.com/docs/atlas/architecture/current/) |
| Data | [SQLite](specific/sqlite/README.md) | [SQLite Documentation](https://www.sqlite.org/docs.html), [Appropriate Uses For SQLite](https://www.sqlite.org/whentouse.html) and [How To Corrupt An SQLite Database File](https://www.sqlite.org/howtocorrupt.html) |
| Data | [Redis and caching](specific/redis/README.md) | [Manage Redis](https://redis.io/docs/latest/operate/oss_and_stack/management/) and [Azure caching guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/caching) |
| Data | [Firebase](specific/firebase/README.md) | [Firebase security checklist](https://firebase.google.com/support/guides/security-checklist) and [launch checklist](https://firebase.google.com/support/guides/launch-checklist) |
| Data | [Supabase](specific/supabase/README.md) | [Supabase Production Checklist](https://supabase.com/docs/guides/deployment/going-into-prod) and [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) |
| Messaging | [Apache Kafka](specific/kafka/README.md) | [Apache Kafka documentation](https://kafka.apache.org/43/) |
| Messaging | [RabbitMQ](specific/rabbitmq/README.md) | [RabbitMQ documentation](https://www.rabbitmq.com/docs) and [production checklist](https://www.rabbitmq.com/docs/production-checklist) |
| Mobile | [Android](specific/android/README.md) | [Guide to app architecture](https://developer.android.com/topic/architecture) |
| Mobile | [Flutter](specific/flutter/README.md) | [Flutter app architecture guide](https://docs.flutter.dev/app-architecture) |
| Mobile | [iOS (Swift and SwiftUI)](specific/ios/README.md) | [SwiftUI documentation](https://developer.apple.com/documentation/swiftui) and [Swift concurrency](https://docs.swift.org/latest/documentation/the-swift-programming-language/concurrency/) |
| Mobile | [React Native and Expo](specific/react-native/README.md) | [React Native documentation](https://reactnative.dev/docs/getting-started) and [Expo documentation](https://docs.expo.dev/workflow/overview/) |
| Desktop | [Desktop apps (Electron and Tauri)](specific/desktop/README.md) | [Electron Security](https://www.electronjs.org/docs/latest/tutorial/security) and [Tauri Security](https://v2.tauri.app/security/) |
| Infrastructure | [Docker](specific/docker/README.md) | [Docker building best practices](https://docs.docker.com/build/building/best-practices/) and [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) |
| Infrastructure | [Kubernetes](specific/kubernetes/README.md) | [Kubernetes configuration good practices](https://kubernetes.io/blog/2025/11/25/configuration-good-practices/) |
| Infrastructure | [OpenTelemetry](specific/opentelemetry/README.md) | [OpenTelemetry documentation](https://opentelemetry.io/docs/) |
| Infrastructure | [AWS](specific/aws/README.md) | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) |
| Infrastructure | [Microsoft Azure](specific/azure/README.md) | [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/) |
| Infrastructure | [Google Cloud](specific/gcp/README.md) | [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework) |
| Infrastructure | [Serverless and edge hosting](specific/web-hosting/README.md) | [Vercel production checklist](https://vercel.com/docs/production-checklist) and [Cloudflare Workers best practices](https://developers.cloudflare.com/workers/best-practices/workers-best-practices/) |
| Infrastructure | [Terraform](specific/terraform/README.md) | [Terraform style guide](https://developer.hashicorp.com/terraform/language/style) |
| Automation | [GitHub Actions](specific/github-actions/README.md) | [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) |
| Automation | [GitLab CI/CD](specific/gitlab-ci/README.md) | [GitLab pipeline security](https://docs.gitlab.com/ci/pipeline_security/) |

To add a platform, copy [`specific/_template`](specific/_template/README.md) and follow [CONTRIBUTING.md](CONTRIBUTING.md).

## Checklists

Every rule of an area in one list, grouped by level and sorted by score, with the tools that can check each rule automatically. Paste one into a pull request, design review or project kickoff:

[General](checklists/general.md) · [Game development](checklists/gamedev.md) · [Unity](checklists/unity.md) · [Godot](checklists/godot.md) · [Unreal](checklists/unreal.md) · [GameMaker](checklists/gamemaker.md) · [Mobile games](checklists/mobile-games.md) · [Steam and PC](checklists/steam.md) · [Game servers](checklists/game-servers.md) · [Web games](checklists/web-games.md) · [Graphics](checklists/graphics.md) · [Web](checklists/web.md) · [React](checklists/react.md) · [Next.js](checklists/nextjs.md) · [Vue](checklists/vue.md) · [Svelte](checklists/svelte.md) · [Angular](checklists/angular.md) · [Astro](checklists/astro.md) · [TypeScript](checklists/typescript.md) · [Node.js](checklists/nodejs.md) · [Python](checklists/python.md) · [Go](checklists/go.md) · [.NET](checklists/dotnet.md) · [Spring Boot](checklists/spring-boot.md) · [Laravel](checklists/laravel.md) · [GraphQL](checklists/graphql.md) · [PostgreSQL](checklists/postgres.md) · [MongoDB](checklists/mongodb.md) · [SQLite](checklists/sqlite.md) · [Redis](checklists/redis.md) · [Firebase](checklists/firebase.md) · [Supabase](checklists/supabase.md) · [Kafka](checklists/kafka.md) · [RabbitMQ](checklists/rabbitmq.md) · [Android](checklists/android.md) · [Flutter](checklists/flutter.md) · [iOS](checklists/ios.md) · [React Native](checklists/react-native.md) · [Desktop](checklists/desktop.md) · [Docker](checklists/docker.md) · [Kubernetes](checklists/kubernetes.md) · [OpenTelemetry](checklists/opentelemetry.md) · [AWS](checklists/aws.md) · [Azure](checklists/azure.md) · [Google Cloud](checklists/gcp.md) · [Hosting](checklists/web-hosting.md) · [Terraform](checklists/terraform.md) · [GitHub Actions](checklists/github-actions.md) · [GitLab CI/CD](checklists/gitlab-ci.md)

## AI skills

The [`skills/`](skills) folder uses the [Agent Skills](https://agentskills.io/specification) format (a folder with a `SKILL.md`), which Claude Code and other agent tools can load.

| Skill | Use it to |
| --- | --- |
| [`ask-guidelines`](skills/ask-guidelines/SKILL.md) | Answer "what do our guidelines say about X?" with the relevant rules by ID, score and source |
| [`architecture-review`](skills/architecture-review/SKILL.md) | Review a codebase, design or PR against these guidelines. Each finding cites the rule and its source |
| [`architecture-decision-record`](skills/architecture-decision-record/SKILL.md) | Write an ADR in [MADR](https://adr.github.io/madr/) format, or follow the project's existing ADR format |
| [`c4-diagram`](skills/c4-diagram/SKILL.md) | Produce [C4](https://c4model.com/) context/container/component diagrams as code |
| [`enforce-guidelines`](skills/enforce-guidelines/SKILL.md) | Set up the checks named under **How to enforce** in a project's CI, commit hooks or editor, each labelled with the rule IDs it enforces |
| [`game-architecture`](skills/game-architecture/SKILL.md) | Design or review the architecture of a game in Unity, Godot, Unreal Engine, GameMaker or a custom engine |

The skills are tested with [evals](evals/README.md) that compare runs with and without the plugin. In the latest full run, every case passed 3 of 3 runs with the plugin. The plugin raised the score by +1.00 on ADRs, +0.75 on guideline questions and +0.50 on Unity reviews, mainly through rule IDs and source links that plain Claude doesn't produce. The newest cases (Next.js and Godot reviews, and setting up checks in CI) have each passed a single run so far.

Maintainers also get two project skills: [`add-guideline`](.claude/skills/add-guideline/SKILL.md) adds guidelines the reference-first way, and [`reverify-sources`](.claude/skills/reverify-sources/SKILL.md) re-checks stale or retired sources.

### Install in Claude Code

The repo is a [Claude Code plugin](https://code.claude.com/docs/en/plugins) and its own marketplace:

```bash
claude plugin marketplace add depuschm/architecture-guidelines
claude plugin install architecture-guidelines@architecture-guidelines
```

The skills then run as `/architecture-guidelines:architecture-review` and so on. Claude also loads them on its own when a request matches.

The plugin has no fixed version, so every commit to `main` is a new release. To receive updates automatically, open `/plugin`, go to **Marketplaces**, select `architecture-guidelines` and choose **Enable auto-update**. Otherwise, update by hand with `claude plugin update architecture-guidelines@architecture-guidelines`. To try the plugin from a local clone without installing it, run `claude --plugin-dir ./architecture-guidelines`.

### Use with other agents

Tools that read [`AGENTS.md`](AGENTS.md) or support Agent Skills can use the `skills/` folders directly. The skills find the guideline files relative to their own location (`../../general`, `../../specific`), so keep the repo layout intact.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). The short version:

1. **Reference first.** Link to an existing guideline before writing a new one.
2. **Every rule has a source.** Each list item in `general/` and `specific/` must contain a link. CI enforces this with [`scripts/check_citations.py`](scripts/check_citations.py).
3. **Every entry has a score.** Score sources in `sources.csv` and rules inline, following [RANKING.md](RANKING.md). Then run `python3 scripts/rank.py fix`, which also gives new rules their ID, sorts the lists and updates SOURCES.md and RULES.md.
4. **Links must work and stay current.** CI runs [lychee](https://lychee.cli.rs/) and [`scripts/verify_sources.py`](scripts/verify_sources.py) on every push and once a week. The script also catches retired pages, and the job summary lists sources not verified in the last year.

### Automation

| What runs | When | Where |
| --- | --- | --- |
| Citation, score and rule ID checks, and plugin validation | Every push and pull request | [`checks.yml`](.github/workflows/checks.yml) |
| Workflow security audit with [zizmor](https://docs.zizmor.sh/), so this repository follows its own [GitHub Actions rules](specific/github-actions/README.md) | Every push and pull request | [`checks.yml`](.github/workflows/checks.yml) |
| Link check and retired-page detection | Every push and pull request, and weekly | [`checks.yml`](.github/workflows/checks.yml) |
| Sources not verified for a year fail the weekly run, and a failed weekly run opens (or updates) an issue | Weekly | [`checks.yml`](.github/workflows/checks.yml) |
| Website build in strict mode (broken links fail it), deployed to GitHub Pages | Pull requests build it, pushes to `main` deploy it | [`site.yml`](.github/workflows/site.yml) |
| Updates of the GitHub Actions and the site generator, tested on this repository before they apply | Weekly | [guidelines-tooling](https://github.com/depuschm/guidelines-tooling), which holds the steps of these workflows |
| Skill evals against real models | When started by hand (needs an `ANTHROPIC_API_KEY` secret) | [`evals.yml`](.github/workflows/evals.yml) |

Issue templates cover suggesting a source, disputing a score, reporting an outdated source and requesting a platform. The decisions behind how this repository works are recorded in [docs/decisions](docs/decisions/README.md).

## License

- **Guideline content and documentation** (`general/`, `specific/` and the Markdown files at the root) is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
- **Code and AI skills** (`scripts/`, `skills/`, `.claude/`, `.claude-plugin/`, `.github/` and config files) are licensed under the [MIT License](LICENSE-CODE).
- The MADR template in [`skills/architecture-decision-record/template.md`](skills/architecture-decision-record/template.md) keeps its original license, MIT OR CC0-1.0.
- Linked third-party sources keep their own licenses. This repository links to them and summarises them. It doesn't copy them.
