<!--
  Rohit Tripathi · GitHub profile README
  The three SVGs in /assets are hand-built and animated with SMIL + CSS.
  IMPORTANT: keep them referenced as <img>. GitHub strips animation from SVG
  pasted inline as markup — referenced as <img> they animate fine.
-->

<img src="assets/banner.svg" width="100%" alt="Rohit Tripathi — Senior Front-End Developer, Angular Specialist, Micro Frontend Architect" />

<p align="center">
  <a href="https://www.rohitripathi.in"><img src="https://img.shields.io/badge/Portfolio-rohitripathi.in-DD0031?style=for-the-badge&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:rttripathi44022@gmail.com"><img src="https://img.shields.io/badge/Email-0E1223?style=for-the-badge&logo=gmail&logoColor=DD0031" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Open_to-Angular_architecture_roles-334155?style=for-the-badge" alt="Open to Angular architecture roles" />
</p>

### I architect Angular front-ends that stay shippable after the team grows.

Twelve years in, the hard part was never the component. It was the fifteenth team touching the
same app, the release train nobody could stop, the design system that drifted in three directions.
So I build **micro frontend shells, shared Angular libraries and state that survives a reload** —
and I ship them into regulated industries where "it works on my machine" ends the conversation.

Financial services at **FIS Global** (Credit Suisse, Nomura). Media analytics at **MarketCast**.
Life sciences at the **American Chemical Society**. Different domains, same job: make a large
front-end feel like one product.

---

## Impact

<img src="assets/impact.svg" width="100%" alt="12+ years building front-ends, 6 remotes federated in production, 18 projects on one shared UI library, 3 regulated domains shipped" />

---

## How my current platform is wired

<img src="assets/architecture.svg" width="100%" alt="SKP Portal architecture: a Module Federation shell with a manifest-driven loader, module cache, NgRx store and CyberArk OAuth2 guards, dynamically loading six remote Angular applications" />

**SKP Portal** is the Micro Frontend shell behind the Scientific Knowledge Platform at ACS
International India. I designed and built it end to end with
[`@angular-architects/module-federation`](https://github.com/angular-architects/module-federation-plugin):

- **Manifest-driven remote loading** — remotes are declared in a manifest, not hard-wired at build
  time. Adding a seventh app is a config change, not a shell release.
- **Loader that behaves under bad networks** — module caching, retry with backoff, and in-flight
  request cancellation so route-hopping never leaves a half-loaded remote on screen.
- **Role-based selective preloading** — only the remotes a user's role can actually reach get
  prefetched, so first paint doesn't pay for the whole platform.
- **NgRx Store + Effects with session hydration** — state rebuilds after a hard refresh or a token
  round-trip; users don't restart their work.
- **CyberArk OAuth2 with multi-guard routes and RBAC** — authentication, entitlement and feature
  guards compose per route instead of one god-guard.

Alongside it I built the **SKP UI Library** — the shared Angular component library now adopted
across all **18 projects** in the Phoenix initiative, designed in Figma with teams in the US and UK.

---

## What I actually reach for

**Framework** — Angular v2 → v20 · AngularJS · Standalone components · Signals-era patterns <br>
**Architecture** — Micro Frontend (Webpack Module Federation) · Angular Libraries · Monorepo · Component-Driven Design <br>
**State** — NgRx (Store, Effects, Selectors) · RxJS · Observables · Session hydration <br>
**UI systems** — Angular Material & CDK · PrimeNG · Bootstrap 5 · Chakra UI · Semantic UI <br>
**Language** — TypeScript · JavaScript ES6+ · HTML5 · CSS3 · SCSS/SASS <br>
**Data & viz** — AG Grid · Highcharts · Recharts <br>
**Security** — CyberArk OAuth2 · Multi-guard route protection · RBAC <br>
**Cloud & CI** — AWS S3 / CloudFront / Lambda · CI/CD · Git · GitLab · Microsoft TFS <br>
**Design** — Figma · Bootstrap Studio · VS Blend <br>
**AI-assisted** — GitHub Copilot · Windsurf · Claude <br>

<p>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/RxJS-B7178C?style=flat-square&logo=reactivex&logoColor=white" alt="RxJS" />
  <img src="https://img.shields.io/badge/NgRx-BA2BD2?style=flat-square&logo=redux&logoColor=white" alt="NgRx" />
  <img src="https://img.shields.io/badge/Module_Federation-2563EB?style=flat-square&logo=webpack&logoColor=white" alt="Webpack Module Federation" />
  <img src="https://img.shields.io/badge/Nx_Monorepo-143055?style=flat-square&logo=nx&logoColor=white" alt="Monorepo" />
  <img src="https://img.shields.io/badge/Angular_Material-3F51B5?style=flat-square&logo=angular&logoColor=white" alt="Angular Material" />
  <img src="https://img.shields.io/badge/PrimeNG-07C160?style=flat-square&logo=primefaces&logoColor=white" alt="PrimeNG" />
  <img src="https://img.shields.io/badge/SCSS-CC6699?style=flat-square&logo=sass&logoColor=white" alt="SCSS" />
  <img src="https://img.shields.io/badge/AG_Grid-0F172A?style=flat-square&logoColor=white" alt="AG Grid" />
  <img src="https://img.shields.io/badge/Highcharts-8085E9?style=flat-square&logo=highcharts&logoColor=white" alt="Highcharts" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

---

## Selected work

<table>
<tr>
<td width="33%" valign="top">

### SKP Portal
*Micro Frontend shell · ACS International India*

A Module Federation host that dynamically loads six independently deployed Angular remotes under
one Scientific Knowledge Platform.

- Manifest-driven dynamic remote loader
- Module cache, retry, request cancellation
- Role-based selective preloading
- NgRx session hydration
- CyberArk OAuth2 + multi-guard routes

</td>
<td width="33%" valign="top">

### SKP UI Library
*Shared Angular library · 18 projects*

The component library the whole Phoenix initiative builds on — one accessible, themed, versioned
surface instead of eighteen drifting ones.

- Component-driven design system
- Published Angular library + semver
- Figma collaboration with US/UK teams
- Adopted across every Phoenix project

</td>
<td width="33%" valign="top">

### Position Manager
*Cleared Derivatives · FIS Global*

Position utility for **Credit Suisse** and **Nomura** trading desks, where a slow grid is a
business problem, not a UX nitpick.

- AG Grid tuned for high-throughput data
- Sub-second render on large position sets
- Led a 5-engineer Angular/Java team
- Front-End Tech Lead on the stream

</td>
</tr>
</table>

---

## Track record

| Period | Role | Where | What it was about |
|---|---|---|---|
| **Dec 2023 — now** | Senior Front-End Developer / MFE Architect | **ACS International India**, Pune | Architected SKP Portal (Module Federation shell, 6 remotes) and the SKP UI Library used by 18 projects |
| **Sep 2022 — Nov 2023** | Senior Front-End Developer | **MarketCast LLC**, Remote | Crosstabs analytics dashboards in Angular 14 + Chakra UI; lazy loading and profiling for heavy datasets |
| **Aug 2019 — Sep 2022** | Front-End Tech Lead | **FIS Global**, Pune | Cleared Derivatives Position Manager for Credit Suisse and Nomura; led a 5-member Angular/Java team |
| **May 2016 — Aug 2019** | Front-End Developer | **TCS** | AngularJS → Angular 2/7 migrations, migration POCs, Service Portal |
| **Mar 2014 — Apr 2016** | Junior Developer | **Syntel (Atos)** | .NET MVC applications and third-party API integrations |

**B.E. Computer Science & Engineering**, 2010 — 2014.

---

## GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=rohit44022&show_icons=true&hide_border=true&bg_color=0E1223&title_color=DD0031&text_color=94A3B8&icon_color=2563EB&ring_color=DD0031" alt="Rohit's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rohit44022&layout=compact&hide_border=true&bg_color=0E1223&title_color=DD0031&text_color=94A3B8&langs_count=8" alt="Most used languages" />
</p>

<p align="center">
  <img width="98%" src="https://streak-stats.demolab.com?user=rohit44022&hide_border=true&background=0E1223&border=334155&stroke=334155&ring=DD0031&fire=DD0031&currStreakLabel=F8FAFC&sideLabels=94A3B8&dates=475569&sideNums=F8FAFC&currStreakNum=F8FAFC" alt="GitHub streak" />
</p>

<p align="center">
  <img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=rohit44022&bg_color=0E1223&color=F8FAFC&title_color=DD0031&line=DD0031&point=2563EB&area=true&area_color=DD0031&hide_border=true" alt="Contribution activity graph" />
</p>

<p align="center">
  <img width="98%" src="https://raw.githubusercontent.com/rohit44022/rohit44022/output/snake.svg" alt="Contribution snake animation" />
</p>

---

## Currently

**Deep in** — Micro Frontend architecture · Angular v20 · Signals · NgRx · design systems at scale <br>
**Exploring** — Module Federation runtime strategies · front-end platform engineering · AI-assisted development workflows <br>
**Open to** — Angular architect and front-end platform roles, Pune or remote <br>

---

## Say hello

<a href="https://www.rohitripathi.in"><img src="https://img.shields.io/badge/Portfolio-rohitripathi.in-DD0031?style=for-the-badge&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:rttripathi44022@gmail.com"><img src="https://img.shields.io/badge/Gmail-0E1223?style=for-the-badge&logo=gmail&logoColor=DD0031" alt="Email" /></a>

<br/>

> *Good architecture is the one nobody has to talk about six months later.*
