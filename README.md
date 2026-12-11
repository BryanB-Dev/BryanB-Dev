<!-- Generated from versions/07-bryanos in BryanB-Dev/profile-readme-versions, from the portfolio data. -->
<div align="center">

<a href="https://bryanb-dev.vercel.app">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <img width="100%" src="./assets/hero-light.svg" alt="BryanOS boots, then runs neofetch: Bryan, full-stack JS / TS developer" />
</picture>
</a>

<sub><code>[bryanos]</code> &nbsp;<a href="#about"><code>1:about</code></a> <a href="#stack"><code>2:stack</code></a> <a href="#projects"><code>3:projects</code></a> <a href="#journey"><code>4:journey</code></a> <a href="#stats"><code>5:stats</code></a> <a href="#contact"><code>6:contact</code></a> &nbsp;<a href="https://bryanb-dev.vercel.app/#shell"><code>7:shell ↗</code></a></sub>

</div>

## `~/about`

```console
guest@bryanos:~$ cat about.md
I'm Bryan, a full-stack JavaScript / TypeScript developer. I build web apps end to
end: interface, API, database and deployment, mostly with Next.js and Node.js.

I wrote my first web page in HTML and CSS in 2018, and my first Discord bots in 2020.
I have not stopped building since.

I add AI where it brings real value: a coach that chats with you, tasks generated with
RAG, photos that an LLM can read. I graduated from the OpenClassrooms Web Developer
program, and I am now in its AI Developer program (French Bac+3/4), where I also learn
SQL, data analysis and machine learning in Python.

I like typed code, accessible components and tools that make everyday life a bit
easier, like the family app I self-host on my NAS.

guest@bryanos:~$ cat now.md
learning:   OpenClassrooms AI Developer, Bac+3/4 (in progress)
building:   Home, a self-hosted family app (Next.js 16, SQLite, Claude API)
shipping:   Next.js apps with AI features
off screen: video games, movies and music
```

## `~/stack`

```console
guest@bryanos:~$ tree ~/stack
~/stack
├── frontend/ React · Next.js · TypeScript · JavaScript · HTML / CSS · Sass ·
│             CSS Modules · Tailwind CSS · shadcn/ui · Responsive design ·
│             React Router · Vite · React Hook Form · Zod · Recharts
├── backend/  Node.js · Express · REST APIs · Swagger · JWT · Better Auth · bcrypt ·
│             Multer · discord.js · PHP · Symfony
├── data/     SQL · Data modeling · Prisma · Drizzle · Mongoose · Sequelize · SQLite ·
│             MySQL · MongoDB
├── ml/       Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter ·
│             Data cleaning · EDA · scikit-learn · Feature engineering ·
│             Classification · Model evaluation
├── ai/       Mistral API · Claude API · Prompt engineering · RAG · LlamaIndex ·
│             Embeddings · NLP · LLM evaluation · Computer vision · Hugging Face ·
│             Pillow
├── quality/  Vitest · Jest · Playwright · Testing Library · ESLint · Prettier ·
│             Accessibility · SEO · Lighthouse · Chrome DevTools
├── method/   Agile · Kanban · User stories · Technical specs · Tech watch
└── tools/    Git · Docker · Vercel · GitHub Pages · pnpm · Linux · Figma · Postman
```

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,html,css,sass,react,nextjs,tailwind,vite,nodejs,express,discordjs,php,symfony,prisma,sqlite,mysql,mongodb,py,sklearn,vitest,docker,vercel,pnpm,git,linux,figma&theme=dark&perline=9" alt="TypeScript, JavaScript, HTML, CSS, Sass, React, Next.js, Tailwind, Vite, Node.js, Express, discord.js, PHP, Symfony, Prisma, SQLite, MySQL, MongoDB, Python, scikit-learn, Vitest, Docker, Vercel, pnpm, Git, Linux, Figma" />
</p>

## `~/projects`

```console
guest@bryanos:~$ ls -la ~/projects     # click a folder to open it
```

<details open>
<summary><code>📂 ~/projects/ai-developer/</code> &nbsp;OpenClassrooms AI Developer · Bac+3/4 · 2025 → now, in progress · 10 files</summary>
<br/>

<table>
<tr>
<td><code>-rw-------</code> <code>2026 </code> <code>abricot.md</code><br/><b>Abricot</b> · Project management with AI-generated tasks<br/><sub><code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>Tailwind CSS</code></sub></td>
<td><sub>private</sub></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2025 </code> <a href="https://github.com/BryanB-Dev/Sportsee"><code>sportsee.md</code></a><br/><b>SportSee</b> · Sports dashboard with an AI coach<br/><sub><code>Next.js</code> <code>React</code> <code>JavaScript</code> <code>Recharts</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Sportsee">repo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2025 </code> <a href="https://github.com/BryanB-Dev/ModeTrends"><code>modetrends.md</code></a><br/><b>ModeTrends</b> · Fashion image segmentation<br/><sub><code>Python</code> <code>Jupyter</code> <code>Hugging Face</code> <code>Pillow</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/ModeTrends">repo</a></td>
</tr>
<tr>
<td><code>-rw-r-----</code> <code>2026 </code> <code>zenassist.md</code><br/><b>ZenAssist</b> · Machine learning vs LLM, on real support tickets<br/><sub><code>Python</code> <code>pandas</code> <code>scikit-learn</code> <code>NLP</code></sub></td>
<td><sub>course project</sub></td>
</tr>
<tr>
<td><code>-rw-r-----</code> <code>2026 </code> <code>technova.md</code><br/><b>TechNova</b> · Predicting employee turnover with machine learning<br/><sub><code>Python</code> <code>pandas</code> <code>NumPy</code> <code>scikit-learn</code></sub></td>
<td><sub>course project</sub></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2026 </code> <a href="https://fisheye-eight.vercel.app/"><code>fisheye.md</code></a><br/><b>FishEye</b> · Accessible photographer platform<br/><sub><code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>Prisma</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Fisheye">repo</a> · <a href="https://fisheye-eight.vercel.app/">demo</a></td>
</tr>
<tr>
<td><code>-rw-r-----</code> <code>2026 </code> <code>bottleneck.md</code><br/><b>BottleNeck</b> · Sales and stock analysis in Python<br/><sub><code>Python</code> <code>pandas</code> <code>NumPy</code> <code>Data cleaning</code></sub></td>
<td><sub>course project</sub></td>
</tr>
<tr>
<td><code>-rw-r-----</code> <code>2025 </code> <code>dataimmo.md</code><br/><b>DataImmo</b> · A real estate database in SQL<br/><sub><code>SQL</code> <code>Data modeling</code> <code>Data cleaning</code></sub></td>
<td><sub>course project</sub></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2025 </code> <a href="https://github.com/BryanB-Dev/Les-Petits-Plats"><code>les-petits-plats.md</code></a><br/><b>Les Petits Plats</b> · Recipes and advanced search<br/><sub><code>Next.js</code> <code>React</code> <code>JavaScript</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Les-Petits-Plats">repo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2025 </code> <a href="https://github.com/BryanB-Dev/OhMyFood"><code>ohmyfood.md</code></a><br/><b>OhMyFood</b> · Restaurant menus with React components<br/><sub><code>Next.js</code> <code>React</code> <code>JavaScript</code> <code>CSS Modules</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/OhMyFood">repo</a></td>
</tr>
</table>

</details>

<details>
<summary><code>📂 ~/projects/web-developer/</code> &nbsp;OpenClassrooms Web Developer · 2023 – 2024 · graduated · 6 files</summary>
<br/>

<table>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://github.com/BryanB-Dev/Mon-Vieux-Grimoire"><code>mon-vieux-grimoire.md</code></a><br/><b>Mon Vieux Grimoire</b> · Book rating API<br/><sub><code>Node.js</code> <code>Express</code> <code>REST</code> <code>MongoDB</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Mon-Vieux-Grimoire">repo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://bryanb-dev.github.io/kasa/"><code>kasa.md</code></a><br/><b>Kasa</b> · Apartment rentals in React<br/><sub><code>React</code> <code>JavaScript</code> <code>Sass</code> <code>Vite</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/kasa">repo</a> · <a href="https://bryanb-dev.github.io/kasa/">demo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://github.com/BryanB-Dev/ArchiWebos"><code>archiwebos.md</code></a><br/><b>ArchiWebos</b> · Interior architect portfolio<br/><sub><code>JavaScript</code> <code>HTML/CSS</code> <code>REST</code> <code>JWT</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/ArchiWebos">repo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://bryanb-dev.github.io/Nina-Carducci/"><code>nina-carducci.md</code></a><br/><b>Nina Carducci</b> · SEO and performance optimization<br/><sub><code>HTML/CSS</code> <code>JavaScript</code> <code>SEO</code> <code>Accessibility</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Nina-Carducci">repo</a> · <a href="https://bryanb-dev.github.io/Nina-Carducci/">demo</a></td>
</tr>
<tr>
<td><code>-rw-r-----</code> <code>2023 </code> <code>qwenta.md</code><br/><b>Menu Maker</b> · Planning a web project for a client<br/><sub><code>Agile</code> <code>Kanban</code> <code>User stories</code> <code>Technical specs</code></sub></td>
<td><sub>course project</sub></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://bryanb-dev.github.io/Booki/"><code>booki.md</code></a><br/><b>Booki</b> · Responsive HTML / CSS integration<br/><sub><code>HTML/CSS</code> <code>Figma</code> <code>GitHub Pages</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Booki">repo</a> · <a href="https://bryanb-dev.github.io/Booki/">demo</a></td>
</tr>
</table>

</details>

<details>
<summary><code>📂 ~/projects/personal/</code> &nbsp;side projects, since 2020 · 4 files</summary>
<br/>

<table>
<tr>
<td><code>-rw-------</code> <code>2026 </code> <code>home.md</code><br/><b>Home</b> · Self-hosted family app<br/><sub><code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>Tailwind CSS</code></sub></td>
<td><sub>private</sub></td>
</tr>
<tr>
<td><code>-rw-------</code> <code>2020+</code> <code>discord-bots.md</code><br/><b>Discord bots</b> · About ten bots for my communities<br/><sub><code>Node.js</code> <code>discord.js</code> <code>JavaScript</code> <code>MongoDB</code></sub></td>
<td><sub>private</sub></td>
</tr>
<tr>
<td><code>-rw-------</code> <code>2024 </code> <code>data-viewers.md</code><br/><b>Data viewers</b> · Explore my Spotify and Discord data<br/><sub><code>Next.js</code> <code>React</code> <code>TypeScript</code> <code>Recharts</code></sub></td>
<td><sub>private</sub></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2024 </code> <a href="https://github.com/BryanB-Dev/github-readme-stats"><code>github-readme-stats.md</code></a><br/><b>github-readme-stats</b> · My own stats instance<br/><sub><code>Node.js</code> <code>JavaScript</code> <code>Vercel</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/github-readme-stats">repo</a></td>
</tr>
</table>

</details>

<details>
<summary><code>📂 ~/projects/bts-sio/</code> &nbsp;BTS SIO, SLAM option · 2022 – 2023 · 3 files</summary>
<br/>

<table>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://github.com/BryanB-Dev/GSB-Share"><code>gsb-share.md</code></a><br/><b>GSB-Share</b> · Expense management platform<br/><sub><code>PHP</code> <code>MySQL</code> <code>HTML/CSS</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/GSB-Share">repo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://github.com/BryanB-Dev/Ticketing"><code>ticketing.md</code></a><br/><b>Ticketing</b> · From a PHP blog to a ticketing tool<br/><sub><code>PHP</code> <code>MySQL</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Ticketing">repo</a></td>
</tr>
<tr>
<td><code>-rw-r--r--</code> <code>2023 </code> <a href="https://bryanb-dev.github.io/Shifumi/"><code>shifumi.md</code></a><br/><b>Shifumi</b> · Rock, paper, scissors<br/><sub><code>HTML/CSS</code> <code>JavaScript</code> <code>GitHub Pages</code></sub></td>
<td><a href="https://github.com/BryanB-Dev/Shifumi">repo</a> · <a href="https://bryanb-dev.github.io/Shifumi/">demo</a></td>
</tr>
</table>

</details>

<sub><code>-rw-r--r--</code> public repo · <code>-rw-------</code> private repo · <code>-rw-r-----</code> course project, not published (notebooks, reports) · every project has its README on the <a href="https://bryanb-dev.vercel.app/#projects">portfolio</a></sub>

## `~/journey`

```console
guest@bryanos:~$ git log --graph --oneline ~/journey
*   4f2a9c1 (HEAD -> main) today · Full-stack JS / TS developer, with AI inside
*   7be21d0 (ai-developer) 2025 → now · OpenClassrooms · AI Developer (in progress)
| * e5b07f1 (side-projects) 2024 → now · Side projects: data tools, a family app, my bots rewritten
* | 3c9d2aa (tag: web-developer) 2023 – 2024 · OpenClassrooms · Web Developer (graduated)
* | 91ad2b4 2022 – 2023 · BTS SIO, SLAM option (first year)
* | 0c0ffee 2022 · Baccalauréat STI2D, SIN (digital systems)
| * b07d15c (tag: first-bot) 2020 – 2021 · My first Discord bots
|/
*   2018c55 (root) 2018 · Hello, world: my first web page
```

## `~/stats`

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://bryanb-dev-github-stats.vercel.app/api?username=bryanb-dev&show_icons=true&rank_icon=github&bg_color=110e1a&title_color=c792ff&icon_color=c792ff&ring_color=c792ff&text_color=ebe6f6&border_color=2d2546" />
  <img height="165" src="https://bryanb-dev-github-stats.vercel.app/api?username=bryanb-dev&show_icons=true&rank_icon=github&bg_color=fbf8f2&title_color=7433e0&icon_color=7433e0&ring_color=7433e0&text_color=28222f&border_color=d9cfbe" alt="GitHub stats" />
</picture>
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://bryanb-dev-github-stats.vercel.app/api/top-langs/?username=bryanb-dev&layout=compact&langs_count=8&hide=jupyter%20notebook,hack&size_weight=0.5&count_weight=0.5&bg_color=110e1a&title_color=c792ff&text_color=ebe6f6&border_color=2d2546" />
  <img height="165" src="https://bryanb-dev-github-stats.vercel.app/api/top-langs/?username=bryanb-dev&layout=compact&langs_count=8&hide=jupyter%20notebook,hack&size_weight=0.5&count_weight=0.5&bg_color=fbf8f2&title_color=7433e0&text_color=28222f&border_color=d9cfbe" alt="Most used languages" />
</picture>
</p>

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=BryanB-Dev&background=110E1A&border=2D2546&stroke=2D2546&ring=C792FF&fire=FF8BD8&currStreakNum=EBE6F6&currStreakLabel=C792FF&sideNums=EBE6F6&sideLabels=EBE6F6&dates=9A91B0" />
  <img src="https://streak-stats.demolab.com?user=BryanB-Dev&background=FBF8F2&border=D9CFBE&stroke=D9CFBE&ring=7433E0&fire=B8237A&currStreakNum=28222F&currStreakLabel=7433E0&sideNums=28222F&sideLabels=28222F&dates=655D71" alt="Contribution streak" />
</picture>
</p>

## `~/pet`

<p align="center">
  <picture>
  <source media="(prefers-color-scheme: dark)" srcset="./codling/codling-dark.svg" />
  <img src="./codling/codling.svg" alt="My codling, a pixel fish that eats my contributions" />
</picture>
</p>

<p align="center"><sub>it eats my commits · <a href="https://github.com/BryanB-Dev/codling">adopt your own codling</a></sub></p>

## `~/contact`

```console
guest@bryanos:~$ ./contact --open
```

<p align="center">
  <a href="https://bryanb-dev.vercel.app"><img src="https://img.shields.io/badge/portfolio-bryanb--dev.vercel.app-c792ff?style=for-the-badge&labelColor=110e1a" alt="Portfolio" /></a>
  <a href="https://bryanb-dev.vercel.app/#shell"><img src="https://img.shields.io/badge/try_the_shell-%24_help-8ee6a8?style=for-the-badge&labelColor=110e1a" alt="Try the interactive shell" /></a>
  <a href="https://www.linkedin.com/in/bryanb-dev"><img src="https://img.shields.io/badge/linkedin-bryanb--dev-7ee0ef?style=for-the-badge&labelColor=110e1a" alt="LinkedIn" /></a>
  <a href="https://www.buymeacoffee.com/bryanb.dev"><img src="https://img.shields.io/badge/buy_me_a_coffee-%E2%98%95-ff8bd8?style=for-the-badge&labelColor=110e1a" alt="Buy Me a Coffee" /></a>
</p>

<details>
<summary><code>guest@bryanos:~$ ls -a</code></summary>
<br/>

```console
.  ..  .secret  about.md  now.md  projects/  stack/  journey/

guest@bryanos:~$ cat .secret
You found the hidden file. Real devs always run ls -a.
The portfolio hides more: try matrix, sudo or npm install bryan in its shell.
```

</details>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=BryanB-Dev&label=visitors&color=c792ff&style=flat-square" alt="Profile views" />
</p>
