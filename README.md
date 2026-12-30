<img src="./engineering.svg" width="100%" alt="Adrián Mindek · Senior Full-Stack Engineer · AI Development · Software Architecture · DevOps">

I’m **Adrián**, a senior full-stack engineer based in Slovakia with **7+ years in commercial software**. I design and ship web applications, integrate AI into products and run the infrastructure behind them.

[Portfolio](https://somdeveloper.sk/) · [LinkedIn](https://www.linkedin.com/in/adrian-mindek/) · [Engineering notes](AI-ENGINEERING.md) · [Stack](#technology-stack) · [Selected projects](#selected-projects) · **Open to remote roles**

## Device updates and systems integration

I worked on a web console for distributing RAUC update bundles to devices. I integrated external systems through their APIs and built an isolated test lab where we could exercise the distribution flow before a rollout.

## Engineering samples

| Project | What to try |
| --- | --- |
| [Device Ping](https://github.com/surzo18/device-ping) · Laravel, React | [Send a reading](https://surzo18.github.io/device-ping/) of 0%, then try 101%. The React form uses synthetic devices in the browser demo. |
| [Booking Engine](https://github.com/surzo18/booking-engine) · Django, PostgreSQL | Book the same room twice at 02:30 when the clocks go back. See how the API distinguishes a repeated hour from a double booking. |
| [Local Transcribe](https://github.com/surzo18/local-transcribe) · SwiftUI, whisper.cpp | Turn a Slovak recording into timed subtitles on a Mac. Audio processing stays on the device. |
| [Observability Lab](https://github.com/surzo18/observability-lab) · Docker, Prometheus, Grafana | Run a synthetic checkout incident and watch how the alert window affects firing and recovery. |
| [Station](https://github.com/surzo18/station-dashboard) · JavaScript | [Replay two incidents](https://surzo18.github.io/station-dashboard/) and see why a healthy API can hide a delayed background job. |
| [Emberfall](https://github.com/surzo18/Emberfall) · Three.js, WebGL | [Race down a volcano](https://surzo18.github.io/Emberfall/Emberfall.html) or trace a landing from the simulation to the camera. |

## AI development

I shipped an LLM-powered Telegram chatbot. I work with OpenAI and Anthropic APIs, structured outputs, tool calls and retrieval using embeddings and vector search.

I used Hermes and Ollama in a local lab to compare local models with hosted APIs. I used Langfuse traces to measure cost per completed task, including retries. [How I choose a model and measure cost →](AI-ENGINEERING.md)

I use Codex and Claude Code daily to trace unfamiliar code, reproduce bugs and write regression tests. I review the changes and own the release.

## Software architecture & DevOps

**Architecture** · I’ve led frontend architecture for a global SaaS product. To keep releases moving during a Laravel 3 to 11 migration, I replaced legacy views incrementally, introduced Vue and moved the build from Webpack to Vite.

**DevOps** · I’ve delivered enterprise releases through Azure DevOps and worked on post-release support. I build CI/CD pipelines with GitHub Actions and GitLab CI. In my lab I run Docker on Linux, manage Proxmox and WireGuard, and use Grafana and Loki to investigate issues.

<a href="https://surzo18.github.io/surzo18/"><img src="https://raw.githubusercontent.com/surzo18/surzo18/gh-pages/northwood/desktop.jpg" width="70%" alt="Northwood desktop dashboard with sample storage, backups and maintenance checks"></a> <a href="https://surzo18.github.io/surzo18/northwood/"><img src="https://raw.githubusercontent.com/surzo18/surzo18/gh-pages/northwood/mobile.jpg" width="25%" alt="Northwood mobile dashboard"></a>

**[Northwood · Home server dashboard](https://surzo18.github.io/surzo18/)** · [Try the interactive demo](https://surzo18.github.io/surzo18/northwood/)

I use Proxmox and LXC to separate media services, development tools and monitoring. This anonymized dashboard uses sample data. Try searching for a service with **Ctrl K**.

## Technology stack

<table>
<tr><td><strong>AI development</strong></td><td><img src="./docs/stack/openai.svg" alt="OpenAI" height="32"> <img src="./docs/stack/anthropic.svg" alt="Anthropic" height="32"> <img src="./docs/stack/codex.svg" alt="Codex" height="32"> <img src="./docs/stack/claude.svg" alt="Claude Code" height="32"> <img src="./docs/stack/langfuse.svg" alt="Langfuse" height="32"></td></tr>
<tr><td><strong>Local AI</strong></td><td><img src="./docs/stack/ollama.svg" alt="Ollama" height="32"> <img src="./docs/stack/hermes.svg" alt="Hermes" height="32"> <img src="./docs/stack/whispercpp.svg" alt="whisper.cpp" height="32"></td></tr>
<tr><td><strong>Languages</strong></td><td><img src="./docs/stack/typescript.svg" alt="TypeScript" height="32"> <img src="./docs/stack/python.svg" alt="Python" height="32"> <img src="./docs/stack/php.svg" alt="PHP" height="32"> <img src="./docs/stack/csharp.svg" alt="C#" height="32"> <img src="./docs/stack/swift.svg" alt="Swift" height="32"> <img src="./docs/stack/lua.svg" alt="Lua" height="32"></td></tr>
<tr><td><strong>Frontend</strong></td><td><img src="./docs/stack/react.svg" alt="React" height="32"> <img src="./docs/stack/vuedotjs.svg" alt="Vue.js" height="32"> <img src="./docs/stack/angular.svg" alt="Angular" height="32"> <img src="./docs/stack/nuxtdotjs.svg" alt="Nuxt" height="32"> <img src="./docs/stack/astro.svg" alt="Astro" height="32"> <img src="./docs/stack/quasar.svg" alt="Quasar" height="32"></td></tr>
<tr><td><strong>Styling</strong></td><td><img src="./docs/stack/css3.svg" alt="CSS" height="32"> <img src="./docs/stack/sass.svg" alt="SCSS" height="32"> <img src="./docs/stack/tailwindcss.svg" alt="Tailwind CSS" height="32"> <img src="./docs/stack/bootstrap.svg" alt="Bootstrap" height="32"></td></tr>
<tr><td><strong>UI &amp; tooling</strong></td><td><img src="./docs/stack/bootstrapui.svg" alt="Bootstrap UI" height="32"> <img src="./docs/stack/materialdesign.svg" alt="Material Icons" height="32"> <img src="./docs/stack/pinia.svg" alt="Pinia" height="32"> <img src="./docs/stack/rxjs.svg" alt="RxJS" height="32"> <img src="./docs/stack/vite.svg" alt="Vite" height="32"></td></tr>
<tr><td><strong>Backend</strong></td><td><img src="./docs/stack/nodedotjs.svg" alt="Node.js" height="32"> <img src="./docs/stack/laravel.svg" alt="Laravel" height="32"> <img src="./docs/stack/dotnet.svg" alt=".NET" height="32"> <img src="./docs/stack/django.svg" alt="Django" height="32"></td></tr>
<tr><td><strong>Java</strong></td><td><img src="./docs/stack/openjdk.svg" alt="Java" height="32"> <img src="./docs/stack/springboot.svg" alt="Spring Boot" height="32"> <img src="./docs/stack/springsecurity.svg" alt="Spring Security" height="32"> <img src="./docs/stack/apachemaven.svg" alt="Maven" height="32"> <img src="./docs/stack/jdbc.svg" alt="JDBC" height="32"></td></tr>
<tr><td><strong>Data</strong></td><td><img src="./docs/stack/postgresql.svg" alt="PostgreSQL" height="32"> <img src="./docs/stack/mysql.svg" alt="MySQL" height="32"> <img src="./docs/stack/mongodb.svg" alt="MongoDB" height="32"> <img src="./docs/stack/redis.svg" alt="Redis" height="32"> <img src="./docs/stack/sqlite.svg" alt="SQLite" height="32"> <img src="./docs/stack/liquibase.svg" alt="Liquibase" height="32"></td></tr>
<tr><td><strong>Testing &amp; quality</strong></td><td><img src="./docs/stack/vitest.svg" alt="Vitest" height="32"> <img src="./docs/stack/playwright.svg" alt="Playwright" height="32"> <img src="./docs/stack/junit5.svg" alt="JUnit" height="32"> <img src="./docs/stack/sonar.svg" alt="Sonar" height="32"></td></tr>
<tr><td><strong>Integration</strong></td><td><img src="./docs/stack/rest.svg" alt="REST APIs" height="32"> <img src="./docs/stack/keycloak.svg" alt="Keycloak" height="32"> <img src="./docs/stack/rauc.svg" alt="RAUC" height="32"> <img src="./docs/stack/hawkbit.svg" alt="Eclipse hawkBit" height="32"></td></tr>
<tr><td><strong>Delivery</strong></td><td><img src="./docs/stack/azuredevops.svg" alt="Azure DevOps" height="32"> <img src="./docs/stack/githubactions.svg" alt="GitHub Actions" height="32"> <img src="./docs/stack/gitlab.svg" alt="GitLab CI" height="32"></td></tr>
<tr><td><strong>Knowledge</strong></td><td><img src="./docs/stack/confluence.svg" alt="Confluence" height="32"> <img src="./docs/stack/obsidian.svg" alt="Obsidian" height="32"></td></tr>
<tr><td><strong>Infrastructure</strong></td><td><img src="./docs/stack/linux.svg" alt="Linux" height="32"> <img src="./docs/stack/docker.svg" alt="Docker" height="32"> <img src="./docs/stack/proxmox.svg" alt="Proxmox" height="32"> <img src="./docs/stack/nginx.svg" alt="NGINX" height="32"> <img src="./docs/stack/openresty.svg" alt="OpenResty" height="32"></td></tr>
<tr><td><strong>Cloud &amp; monitoring</strong></td><td><img src="./docs/stack/microsoftazure.svg" alt="Azure" height="32"> <img src="./docs/stack/grafana.svg" alt="Grafana" height="32"> <img src="./docs/stack/prometheus.svg" alt="Prometheus" height="32"> <img src="./docs/stack/kibana.svg" alt="Kibana" height="32"></td></tr>
</table>

## Work in production

<p align="center">
  <a href="https://infinityfitclub.sk/" title="Infinity Fitclub · Bilingual gym website"><img src="./docs/products/infinity.png" alt="Infinity Fitclub" width="23%"></a>
  <a href="https://vincario.com/"><img src="./docs/products/vincario.png" alt="Vincario" width="23%"></a>
  <a href="https://refresher.sk/"><img src="./docs/products/refresher.png" alt="Refresher" width="23%"></a>
  <a href="https://www.smartbooks.sk/"><img src="./docs/products/smartbooks.png" alt="SmartBooks" width="23%"></a>
  <br>
  <a href="https://vindecoder.eu/"><img src="./docs/products/decoder.png" alt="VIN Decoder" width="23%"></a>
  <a href="https://news.refresher.sk/"><img src="./docs/products/news.png" alt="Refresher News" width="23%"></a>
  <a href="https://vincario.com/vin-scanner/"><img src="./docs/products/scanner.png" alt="VIN Scanner" width="23%"></a>
</p>

## Selected projects

<table>
<tr>
<td width="50%"><a href="https://surzo18.github.io/Emberfall/Emberfall.html"><img width="100%" src="https://raw.githubusercontent.com/surzo18/Emberfall/main/screenshots/launch.jpg" alt="Helicopter above the volcano at the start of Emberfall"></a></td>
<td width="50%"><strong><a href="https://github.com/surzo18/Emberfall">Emberfall</a></strong><br><br>A downhill race through lava, mine tunnels and wingsuit routes. The entire game runs from one HTML file.<br><br>Three.js · WebGL 2<br><a href="https://surzo18.github.io/Emberfall/Emberfall.html">Play in browser</a> · <a href="https://github.com/surzo18/Emberfall">Source</a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/surzo18/couchy-tv-open/blob/main/docs/ARCHITECTURE.md"><img width="100%" src="https://raw.githubusercontent.com/surzo18/couchy-tv-open/main/docs/screenshots/home-aurora.png" alt="Android TV home screen with Jellyfin controls"></a></td>
<td width="50%"><strong><a href="https://github.com/surzo18/couchy-tv-open">Couchy TV Open</a></strong><br><br>I maintain this edition of Couchy Launcher for Android TV, with Jellyfin, video wallpapers and remote navigation.<br><br>Kotlin · Jetpack Compose<br><a href="https://github.com/surzo18/couchy-tv-open/blob/main/docs/ARCHITECTURE.md">Architecture</a> · <a href="https://github.com/surzo18/couchy-tv-open">Source</a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/surzo18/hangout-card-game#mobile-checkout"><img width="100%" src="https://raw.githubusercontent.com/surzo18/hangout-card-game/main/screenshots/storefront.jpg" alt="Hangout storefront with an illustrated cast of party animals"></a></td>
<td width="50%"><strong><a href="https://github.com/surzo18/hangout-card-game">Hangout</a></strong><br><br>I made a physical card game and built its store. Follow an order from pickup point selection to Stripe webhooks and invoicing.<br><br>Laravel · Stripe · Packeta<br><a href="https://github.com/surzo18/hangout-card-game#mobile-checkout">Checkout and admin screens</a> · <a href="https://github.com/surzo18/hangout-card-game">Source</a></td>
</tr>
<tr>
<td width="50%"><a href="https://surzo18.github.io/framecraft-portfolio/en/"><img width="100%" src="https://raw.githubusercontent.com/surzo18/framecraft-portfolio/main/screenshots/projects.jpg" alt="Film portfolio with category filters"></a></td>
<td width="50%"><strong><a href="https://github.com/surzo18/framecraft-portfolio">Framecraft</a></strong><br><br>A bilingual portfolio for a film editor. One content model powers both languages and generates static project pages.<br><br>Astro · TypeScript · Tailwind CSS<br><a href="https://surzo18.github.io/framecraft-portfolio/en/">Live demo</a> · <a href="https://github.com/surzo18/framecraft-portfolio">Source</a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/surzo18/device-ping"><img width="42%" src="https://raw.githubusercontent.com/surzo18/device-ping/main/docs/search.jpg" alt="Sensor selection"></a> <a href="https://github.com/surzo18/device-ping"><img width="42%" src="https://raw.githubusercontent.com/surzo18/device-ping/main/docs/sent.jpg" alt="Saved battery reading"></a></td>
<td><strong><a href="https://github.com/surzo18/device-ping">Device Ping</a></strong><br><br>Search registered devices, validate a battery reading and inspect the saved result. The picker uses cursor pagination.<br><br>Laravel · React · TypeScript<br><a href="https://surzo18.github.io/device-ping/">Try the demo</a> · <a href="https://github.com/surzo18/device-ping/tree/main/backend/tests/Feature">API tests</a> · <a href="https://github.com/surzo18/device-ping/actions">CI</a></td>
</tr>
<tr>
<td><a href="https://surzo18.github.io/game-of-life-parallel/"><img width="100%" src="https://raw.githubusercontent.com/surzo18/game-of-life-parallel/main/docs/board.jpg" alt="Interactive Game of Life board"></a></td>
<td><strong><a href="https://github.com/surzo18/game-of-life-parallel">Game of Life</a></strong><br><br>Step through a cellular automaton in the browser, then compare how three implementations split the grid across workers.<br><br>C# · C++ · TypeScript<br><a href="https://surzo18.github.io/game-of-life-parallel/">Interactive board</a> · <a href="https://github.com/surzo18/game-of-life-parallel">Source</a></td>
</tr>
</table>

- [**Python in the classroom**](https://github.com/surzo18/python-course-sk) · Slovak lessons from two years of teaching programming.

I work in English, Slovak and Czech. [Get in touch on LinkedIn](https://www.linkedin.com/in/adrian-mindek/).
