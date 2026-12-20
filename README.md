<!--
  Rohit Tripathi · GitHub profile README
  The four SVGs in /assets are hand-built and animated with SMIL + CSS.
  IMPORTANT: keep them referenced as <img>. GitHub strips animation from SVG
  pasted inline as markup — referenced as <img> they animate fine.

  Colour: GitHub strips inline CSS from markdown, so coloured text here is done
  with shields.io badges (hex from the SVG palette) and native > [!NOTE] alerts.
  Palette: DD0031 Angular red · 7C3AED purple · 2563EB blue · 22C55E green ·
  F59E0B amber · 94A3B8 muted.
-->

<img src="assets/banner.svg" width="100%" alt="Rohit Tripathi — Senior Front-End Developer, Angular Specialist, Micro Frontend Architect" />

<p align="center">
  <a href="https://www.rohitripathi.in"><img src="https://img.shields.io/badge/Portfolio-rohitripathi.in-DD0031?style=for-the-badge&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:rttripathi44022@gmail.com"><img src="https://img.shields.io/badge/Email-0E1223?style=for-the-badge&logo=gmail&logoColor=DD0031" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Pune_or_remote-F59E0B?style=for-the-badge&logoColor=white" alt="Based in Pune, open to remote" />
</p>

### Angular, mostly. Micro frontends, lately.

I'm a front-end developer in Pune. I've been writing Angular since v2, which also means
I've migrated more AngularJS than I'd care to list.

Right now I look after the shell app behind a scientific research platform — one host
loading six independently deployed Angular remotes — plus the component library the rest
of the org builds on. Not much of that work is components. It's mostly making sure
eighteen projects can ship on their own schedule without breaking each other.

Before this: trading tools at FIS for the Credit Suisse and Nomura desks, analytics
dashboards at MarketCast, enterprise migrations at TCS. Regulated industries, mostly,
which is a polite way of saying nothing ships without an audit trail.

> [!NOTE]
> Open to **Angular architect** and **front-end platform** roles. Pune or remote.

---

## Impact

<img src="assets/impact.svg" width="100%" alt="12+ years building front-ends, 6 remotes federated in production, 18 projects on one shared UI library, 3 regulated domains shipped" />

---

## How my current platform is wired

<img src="assets/architecture.svg" width="100%" alt="SKP Portal architecture: a Module Federation shell with a manifest-driven loader, module cache, NgRx store and CyberArk OAuth2 guards, dynamically loading six remote Angular applications" />

**SKP Portal** is the shell behind the Scientific Knowledge Platform at ACS International
India. I built it with
[`@angular-architects/module-federation`](https://github.com/angular-architects/module-federation-plugin).
The parts that took the longest to get right:

<img src="https://img.shields.io/badge/loader-DD0031?style=flat-square&logoColor=white" alt="loader" /> &nbsp;**Remotes come from a manifest, not the build.** Adding a seventh app is a config
change. Nobody has to cut a shell release for it.

<img src="https://img.shields.io/badge/resilience-7C3AED?style=flat-square&logoColor=white" alt="resilience" /> &nbsp;**The loader assumes the network is bad.** Module caching, retry with backoff, and
cancelling in-flight requests — so hopping between routes never strands half a remote on screen.

<img src="https://img.shields.io/badge/performance-2563EB?style=flat-square&logoColor=white" alt="performance" /> &nbsp;**Preloading follows your role.** Only the remotes you can actually reach get
prefetched, so first paint doesn't pay for the whole platform.

<img src="https://img.shields.io/badge/state-38BDF8?style=flat-square&logoColor=white" alt="state" /> &nbsp;**NgRx Store + Effects with session hydration.** A hard refresh or a token round-trip
rebuilds state instead of throwing away whatever you were in the middle of.

<img src="https://img.shields.io/badge/security-22C55E?style=flat-square&logoColor=white" alt="security" /> &nbsp;**CyberArk OAuth2, multi-guard routes.** Auth, entitlement and feature guards compose
per route. No single god-guard that everyone is afraid to touch.

Alongside it there's the **SKP UI Library** — the shared Angular component library now used
across all 18 projects in the Phoenix initiative, designed in Figma with teams in the US and UK.
One themed, versioned surface instead of eighteen that drift.

---

## What I actually reach for

<img src="https://img.shields.io/badge/Framework-DD0031?style=flat-square&logoColor=white" alt="Framework" /> &nbsp;Angular v2 → v20 · AngularJS · Standalone components · Signals-era patterns <br>
<img src="https://img.shields.io/badge/Architecture-7C3AED?style=flat-square&logoColor=white" alt="Architecture" /> &nbsp;Micro Frontend (Webpack Module Federation) · Angular Libraries · Monorepo · Component-Driven Design <br>
<img src="https://img.shields.io/badge/State-2563EB?style=flat-square&logoColor=white" alt="State" /> &nbsp;NgRx (Store, Effects, Selectors) · RxJS · Observables · Session hydration <br>
<img src="https://img.shields.io/badge/UI_systems-38BDF8?style=flat-square&logoColor=white" alt="UI systems" /> &nbsp;Angular Material & CDK · PrimeNG · Bootstrap 5 · Chakra UI · Semantic UI <br>
<img src="https://img.shields.io/badge/Language-22C55E?style=flat-square&logoColor=white" alt="Language" /> &nbsp;TypeScript · JavaScript ES6+ · HTML5 · CSS3 · SCSS/SASS <br>
<img src="https://img.shields.io/badge/Data_&_viz-F59E0B?style=flat-square&logoColor=white" alt="Data and viz" /> &nbsp;AG Grid · Highcharts · Recharts <br>
<img src="https://img.shields.io/badge/Security-EF4444?style=flat-square&logoColor=white" alt="Security" /> &nbsp;CyberArk OAuth2 · Multi-guard route protection · RBAC <br>
<img src="https://img.shields.io/badge/Cloud_&_CI-0EA5E9?style=flat-square&logoColor=white" alt="Cloud and CI" /> &nbsp;AWS S3 / CloudFront / Lambda · CI/CD · Git · GitLab · Microsoft TFS <br>
<img src="https://img.shields.io/badge/Design-EC4899?style=flat-square&logoColor=white" alt="Design" /> &nbsp;Figma · Bootstrap Studio · VS Blend <br>
<img src="https://img.shields.io/badge/AI_assisted-A78BFA?style=flat-square&logoColor=white" alt="AI assisted" /> &nbsp;GitHub Copilot · Windsurf · Claude <br>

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

<img src="https://img.shields.io/badge/SKP_Portal-DD0031?style=for-the-badge&logoColor=white" alt="SKP Portal" />

*Micro Frontend shell · ACS International India*

A Module Federation host that pulls in six independently deployed Angular remotes and makes
them feel like one application.

- Manifest-driven remote loader
- Module cache, retry, request cancellation
- Preloading based on your role
- NgRx session hydration
- CyberArk OAuth2 + multi-guard routes

</td>
<td width="33%" valign="top">

<img src="https://img.shields.io/badge/SKP_UI_Library-7C3AED?style=for-the-badge&logoColor=white" alt="SKP UI Library" />

*Shared Angular library · 18 projects*

The component library the Phoenix initiative builds on. Started because four teams had four
different buttons.

- Component-driven design system
- Published Angular library, semver
- Figma work with the US and UK teams
- In use across every Phoenix project

</td>
<td width="33%" valign="top">

<img src="https://img.shields.io/badge/Position_Manager-2563EB?style=for-the-badge&logoColor=white" alt="Position Manager" />

*Cleared Derivatives · FIS Global*

Position utility for the **Credit Suisse** and **Nomura** desks, where a slow grid is a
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

<img src="assets/journey.svg" width="100%" alt="Career journey: ACS International India Dec 2023 to now as Senior Front-End Developer and Micro Frontend Architect; MarketCast LLC Sep 2022 to Nov 2023; FIS Global Aug 2019 to Sep 2022 as Front-End Tech Lead; Tata Consultancy Services May 2016 to Aug 2019; Syntel (Atos) Mar 2014 to Apr 2016; B.E. Computer Science and Engineering 2010 to 2014" />

---

## GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=rohit44022&show_icons=true&hide_border=true&bg_color=0E1223&title_color=DD0031&text_color=94A3B8&icon_color=2563EB&ring_color=DD0031" alt="Rohit's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rohit44022&layout=compact&hide_border=true&bg_color=0E1223&title_color=DD0031&text_color=94A3B8&langs_count=8" alt="Most used languages" />
</p>

<p align="center">
  <img width="98%" src="https://streak-stats.demolab.com?user=rohit44022&hide_border=true&background=0E1223&border=334155&stroke=334155&ring=DD0031&fire=DD0031&currStreakLabel=F8FAFC&sideLabels=94A3B8&dates=94A3B8&sideNums=F8FAFC&currStreakNum=F8FAFC" alt="GitHub streak" />
</p>

<p align="center">
  <img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=rohit44022&bg_color=0E1223&color=F8FAFC&title_color=DD0031&line=DD0031&point=2563EB&area=true&area_color=DD0031&hide_border=true" alt="Contribution activity graph" />
</p>

<p align="center">
  <img width="98%" src="https://raw.githubusercontent.com/rohit44022/rohit44022/output/snake.svg" alt="Contribution snake animation" />
</p>

---

## Currently

<img src="https://img.shields.io/badge/deep_in-DD0031?style=flat-square&logoColor=white" alt="deep in" /> &nbsp;Micro frontend architecture, Angular v20, signals, design systems that more than one team uses <br>
<img src="https://img.shields.io/badge/figuring_out-7C3AED?style=flat-square&logoColor=white" alt="figuring out" /> &nbsp;Module Federation runtime strategies, and how much of my job AI tooling actually takes off my plate <br>
<img src="https://img.shields.io/badge/open_to-F59E0B?style=flat-square&logoColor=white" alt="open to" /> &nbsp;Angular architect and front-end platform roles, Pune or remote <br>

---

## Say hello

<a href="https://www.rohitripathi.in"><img src="https://img.shields.io/badge/Portfolio-rohitripathi.in-DD0031?style=for-the-badge&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:rttripathi44022@gmail.com"><img src="https://img.shields.io/badge/Gmail-0E1223?style=for-the-badge&logo=gmail&logoColor=DD0031" alt="Email" /></a>

<br/>

Happy to talk shop about micro frontends — including the parts that didn't work.
