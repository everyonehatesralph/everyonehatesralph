<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="560" alt="Everyone hates Ralph. A pen crosses out hates and writes hires. Frontend engineer.">
</picture>

I'm Ralph Joshua, a frontend engineer in the Philippines. I build the part of your product that people see and use. When it needs a backend, I build that too.

**Open for freelance work.** &nbsp;[Email](mailto:seromines.ralphjoshuaa@gmail.com) &nbsp;/&nbsp; [Portfolio](https://everyonehatesralph.github.io/prtfol/) &nbsp;/&nbsp; [Facebook](https://www.facebook.com/ralphofficiallll) &nbsp;/&nbsp; [Instagram](https://www.instagram.com/ralphofficiallll)

<br>

### What I can build for you

- **Websites:** landing pages and marketing sites that work well on phones, like [Sero Studio](#sero-studio)
- **Web apps:** dashboards and portals with sign-in, roles and file handling, like [NCMF DMS](#ncmf-region-10-dms)
- **Interfaces:** design systems, motion, dark mode and accessible components, like [Peech](#peech)
- **Full stack:** the database, API, email and deployment behind any of those
- **AI workflows:** agents that do the work and stop for a person to approve it, like [AI Office](#ai-office)

<br>

### Sero Studio

<a href="https://seroq.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/sero-dark.svg"><img src="./assets/sero-light.svg" width="320" alt="An envelope opens and a card with a heart rises out of it."></picture></a>

My e-invitation studio, for weddings, debuts and other celebrations. [Visit the site](https://seroq.vercel.app)

- **Frontend:** scroll-driven motion, light and dark themes, and hero artwork cropped for phones
- **Backend:** an inquiry form that saves to Postgres and a private inbox to read it in

<details>
<summary>More details</summary>
<br>

- Live wedding and debut invitations that clients can open and try
- Motion built with GSAP, with a calmer version for people who ask for less movement
- Inquiries are rate limited, and sending twice never creates a duplicate
- Each inquiry gets a reference number

`Next.js 16` `React 19` `TypeScript` `Tailwind 4` `GSAP` `Postgres` `Drizzle` `Vercel`

</details>

<br>

### Peech

<a href="https://peechinteractive.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/peech-dark.svg"><img src="./assets/peech-light.svg" width="440" alt="Say it out loud. A voice wave is drawn, and the answer is nice!"></picture></a>

A platform where students practice speaking English out loud, made by the Peech Interactive team. [Visit the site](https://peechinteractive.com)

- **My role:** web frontend engineer, developer, architect and designer
- **What I work on:** the lesson player, learning path, landing page, and student, teacher and admin screens
- **The hard bit:** speaking aloud is scary, so every slide has one obvious next step and a try always counts

<details>
<summary>More details</summary>
<br>

- Lessons move from listening to speaking, dialogue and AI conversation practice
- Live audio waveform with recording and playback
- Placement tests, pronunciation quizzes and skill tests
- Class rosters, progress and analytics for teachers and schools
- A lesson editor for the people who write the curriculum
- Light and dark themes, keyboard shortcuts, large touch targets and reduced motion, aiming for WCAG 2.1 AA

`Vue 3` `TypeScript` `Inertia` `Tailwind 4` `GSAP` `Laravel 12` `MySQL`

</details>

<br>

### NCMF Region 10 DMS

<a href="https://ncmf-region10-dms.vercel.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/ncmf-dark.svg"><img src="./assets/ncmf-light.svg" width="420" alt="Three documents are drawn and each one is stamped filed."></picture></a>

The document system for the National Commission on Muslim Filipinos in Northern Mindanao. [Visit the site](https://ncmf-region10-dms.vercel.app/)

- **My role:** full-stack developer
- **Frontend:** a two-pane folder browser, in-app previews, five calendar views, and English, Filipino and Bisaya
- **Backend:** access by division, approvals, notifications and an audit log of who did what and when

<details>
<summary>More details</summary>
<br>

- Upload files up to 100 MB or whole folders, with duplicates detected
- Previews for PDF, images, video, audio, CSV and text
- File locking, versions, sharing with named people, and trash with restore
- Four sensitivity levels, upload quotas and an approval queue
- Staff directory where each person chooses which numbers are visible
- Who is online, guided tours, dark mode, and layouts that work on phones
- Google sign-in with an emailed code, and accounts only by approval

`Next.js 16` `React 19` `TypeScript` `Tailwind 4` `Supabase` `Upstash Redis` `Vercel`

</details>

<br>

### AI Office

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/ai-office-dark.svg"><img src="./assets/ai-office-light.svg" width="560" alt="Orion plans, Nova builds, tests in Docker fail, Nova fixes them, they pass, Atlas and Vega review, Ralph signs, and it merges."></picture>

A desktop app, also called Headquarterz, where AI agents work as a software team on a real repository. Nothing merges until I approve it. Still being built.

- **Frontend:** a quest board, approval center and settings, plus a live pixel-art office where you can watch the agents
- **Automation:** agents plan, build, test, fix and review, and a state machine decides each step

<details>
<summary>How the automation works</summary>
<br>

| Step | Who | What happens |
|:--|:--|:--|
| Plan | Orion (Codex) | Reads the repository and writes a plan, which I can require to approve first |
| Build | Nova (Claude Code) | Writes the code in its own git worktree, so my branch stays untouched |
| Test | Docker | Runs the tests with no network and read-only code. The exit code decides |
| Fix | Nova | Gets the failed run and tries again, up to a limit |
| Review | Atlas and Vega (Codex) | Read-only QA and code review. The agent that wrote the code never reviews it |
| Gates | The app | Checks quality gates. Anything that fails or isn't built yet blocks, unless I waive the unbuilt ones |
| Approve | Me | I see every line, then approve or send it back |
| Merge | The app | One commit of exactly what was tested. Nothing is ever pushed |

- Every step goes into a log that shows if anyone has edited it
- Agents run without a shell, behind a command allowlist, and secrets are removed from their output
- The office follows real status, with day and night from the clock and working agents at their desks
- Off duty, they play pickleball, basketball and putting by the real rules
- Not built yet: pull requests, security scans, and the research agent's connection

`Vue 3` `TypeScript` `PixiJS` `Tauri 2` `Rust` `Python` `SQLite` `Docker`

</details>

<br>

### What I work with

**Mostly:** TypeScript, React, Next.js, Vue, HTML, CSS, Tailwind, GSAP<br>
**Also:** Laravel, Python, Postgres, MySQL, Supabase, Docker, Vercel, Git

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/hi-dark.svg"><img src="./assets/hi-light.svg" width="400" alt="Got something to build? An arrow points to the links below."></picture>

Tell me what it is and who it's for. We agree on scope and schedule before I start, and you see a preview before it launches.

[seromines.ralphjoshuaa@gmail.com](mailto:seromines.ralphjoshuaa@gmail.com) &nbsp;/&nbsp; [Portfolio](https://everyonehatesralph.github.io/prtfol/) &nbsp;/&nbsp; [Facebook](https://www.facebook.com/ralphofficiallll) &nbsp;/&nbsp; [Instagram](https://www.instagram.com/ralphofficiallll)
