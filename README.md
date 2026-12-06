<!-- ═══════════════════════════════════════════════════════════════════════════
     Profile README · @pablomtecnologia
     Pablo Martínez Fernández — Radar/RF Test Automation · Embedded · Full Stack
     ═══════════════════════════════════════════════════════════════════════════ -->

<!-- ─────────────── HERO ─────────────── -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=venom&color=0:020617,40:0B1E3F,75:0369A1,100:22D3EE&height=260&section=header&text=Pablo%20Mart%C3%ADnez%20Fern%C3%A1ndez&fontSize=46&fontColor=E0F2FE&fontAlignY=38&desc=Where%20radar%20hardware%20meets%20clean%20software&descSize=18&descAlignY=58&descAlign=50&animation=fadeIn&stroke=22D3EE&strokeWidth=1" alt="Pablo Martínez Fernández — Where radar hardware meets clean software"/>
</p>

<table align="center" border="0">
<tr>
<td width="200" align="center" valign="middle">
  <img src="https://i.imgur.com/lF7pKXW.jpeg" width="180" alt="Pablo Martínez Fernández"/>
</td>
<td valign="middle">

### 👋 Hi, I'm Pablo
**Test-automation & embedded software engineer @ Indra — Defence & Radar.**

I write the software that talks to RF hardware: Python automation that measures, calibrates and validates radar equipment, FPGA-side instrumentation, and the HMIs and web platforms people use to drive it.

📡 7+ years across **RF hardware → firmware → full-stack software**<br/>
🏭 Defence · Aerospace · Naval · Anti-drone · Public sector · Healthcare<br/>
📍 Cantabria / Madrid, Spain · 🇪🇸 Spanish · 🇬🇧 English<br/>
🎓 B.Sc. Computer Engineering (in progress, UDIMA)

</td>
</tr>
</table>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=800&color=22D3EE&center=true&vCenter=true&width=820&lines=%3E+Automating+radar+%26+RF+test+benches+in+Python;%3E+FPGA+instrumentation+with+Xilinx+VIO+%2F+Vivado;%3E+HMIs+for+measurement+equipment+(LabVIEW+%E2%86%92+Python+%E2%86%92+Web);%3E+Java+%2B+Spring+Boot+%2B+Angular+in+production;%3E+Hardware+that+works.+Software+that+lasts." alt="Typing animation with Pablo's specialties"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=pablomtecnologia&label=Profile%20views&color=0369A1&style=for-the-badge&labelColor=020617" alt="Profile views"/>
  <a href="https://github.com/pablomtecnologia?tab=followers"><img src="https://img.shields.io/github/followers/pablomtecnologia?label=Followers&style=for-the-badge&color=0369A1&labelColor=020617&logo=github" alt="Followers"/></a>
  <img src="https://img.shields.io/badge/Open%20to-Opportunities-22C55E?style=for-the-badge&labelColor=020617" alt="Open to opportunities"/>
  <img src="https://img.shields.io/badge/Sector-Defence%20%26%20Aerospace-0EA5E9?style=for-the-badge&labelColor=020617" alt="Defence & Aerospace"/>
</p>

<!-- Contact badges: uncomment and fill in your real links
<p align="center">
  <a href="https://www.linkedin.com/in/TU-USUARIO"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:TU-EMAIL"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://TU-PORTFOLIO"><img src="https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>
-->

---

## 🧬 `whoami`

```python
from dataclasses import dataclass, field

@dataclass
class Engineer:
    name: str = "Pablo Martínez Fernández"
    role: str = "Test Automation & Embedded Software Engineer"
    company: str = "Indra — Defence & Radar Systems"
    based_in: tuple = ("Cantabria", "Madrid", "Spain")

    daily_driver: list = field(default_factory=lambda: [
        "Python test & calibration automation for radar / RF hardware",
        "FPGA debugging & live signal probing (Xilinx VIO, Vivado)",
        "Lab instrumentation control: signal generators, analyzers, power meters",
    ])
    also_ships: list = field(default_factory=lambda: [
        "Java · Spring Boot · Angular · .NET · SQL · Docker · AWS",
        "HMIs for measurement equipment (LabVIEW → Python → Web)",
    ])
    standards: tuple = ("ECSS", "MIL-STD-883")
    superpower: str = "Speaks both oscilloscope and REST API"

    def value(self) -> str:
        return ("Lab-grade precision + automated validation + strict compliance, "
                "delivered through clean, maintainable software.")

me = Engineer()
```

---

## 🛰️ Career as a commit history

```mermaid
%%{init: { 'theme': 'dark', 'gitGraph': { 'mainBranchName': 'career', 'showCommitLabel': true } } }%%
gitGraph
    commit id: "2017 · Clipeo Telecom · EMF measurement"
    branch rf-hardware
    checkout rf-hardware
    commit id: "2019 · Erzia · RF systems"
    commit id: "LabVIEW HMIs for test"
    commit id: "2022 · Arquimea · SkyBlock"
    checkout career
    merge rf-hardware id: "HW + SW mindset"
    branch software
    checkout software
    commit id: "2024 · LKS NEXT · Full Stack"
    commit id: "Osakidetza · Sodercan"
    checkout career
    merge software id: "Full picture"
    commit id: "2025 · Indra · Radar" type: HIGHLIGHT tag: "now"
```

---

## 🏢 Experience

<table>
<tr>
<td width="140"><b>2025 — Now</b></td>
<td>
<img src="https://img.shields.io/badge/Indra-Defence%20%26%20Radar-0369A1?style=flat-square&labelColor=020617"/>
<br/><b>Embedded / Test Automation Software Engineer</b>
<ul>
<li>Python automation for measurement, calibration and verification of radar and RF equipment (incl. a pulse radar program and its signal units).</li>
<li>FPGA-side debugging and live signal monitoring with Xilinx VIO; low-level analysis of signal behaviour.</li>
<li>Driving lab instrumentation end-to-end to cut manual test time and make results reproducible.</li>
</ul>
<code>Python</code> <code>FPGA</code> <code>Xilinx VIO</code> <code>RF instrumentation</code> <code>HIL testing</code> <code>Unix/Cygwin</code>
</td>
</tr>
<!-- TTI: rellena las fechas y descomenta
<tr>
<td width="140"><b>20XX — 20XX</b></td>
<td>
<img src="https://img.shields.io/badge/TTI-RF%20%26%20Microwave-0369A1?style=flat-square&labelColor=020617"/>
<br/><b>Test Software Developer</b>
<ul><li>HMI development for equipment measurement and test with LabVIEW.</li></ul>
<code>LabVIEW</code> <code>RF test</code> <code>Instrumentation</code>
</td>
</tr>
-->
<tr>
<td><b>2024 — 2025</b></td>
<td>
<img src="https://img.shields.io/badge/LKS%20NEXT-Digital%20Transformation-0369A1?style=flat-square&labelColor=020617"/>
<br/><b>Full Stack Developer</b>
<ul>
<li>Internal hospital-management tools for <b>Osakidetza</b> (Basque Health Service): process automation and protection of sensitive data.</li>
<li>Public-grant platform for <b>Sodercan</b> (Government of Cantabria): complex dynamic forms, real-time validation, OAuth2 flows.</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Angular</code> <code>.NET</code> <code>SQL Server</code> <code>Docker</code> <code>Clean Architecture</code>
</td>
</tr>
<tr>
<td><b>2019 — 2024</b></td>
<td>
<img src="https://img.shields.io/badge/Erzia%20Technologies-Aerospace%20%26%20Naval%20RF-0369A1?style=flat-square&labelColor=020617"/>
<br/><b>RF Systems Design, Build & Test</b>
<ul>
<li>Design, procurement and build of RF electronics for aerospace and naval customers (main customer: <b>Hensoldt</b>).</li>
<li>LabVIEW HMIs for equipment measurement; control programming and technical validation to <b>ECSS</b> and <b>MIL-STD-883</b>.</li>
</ul>
<code>RF</code> <code>LabVIEW</code> <code>ECSS</code> <code>MIL-STD-883</code> <code>HW/SW integration</code>
</td>
</tr>
<tr>
<td><b>2022</b></td>
<td>
<img src="https://img.shields.io/badge/Arquimea-SkyBlock%20Anti--Drone-0369A1?style=flat-square&labelColor=020617"/>
<br/><b>Electronics — Counter-UAS system</b>
<ul><li>Electronic design, component selection, prototype assembly and field validation of a portable counter-drone system.</li></ul>
<code>RF</code> <code>Electronics</code> <code>Field testing</code>
</td>
</tr>
<tr>
<td><b>2017 — 2018</b></td>
<td>
<img src="https://img.shields.io/badge/Clipeo%20Telecom-Telecommunications-0369A1?style=flat-square&labelColor=020617"/>
<br/><b>Telecom Projects</b>
<ul><li>High-precision electromagnetic-field measurement campaigns for Spain's Ministry of Industry.</li></ul>
<code>Telecom</code> <code>RF measurement</code>
</td>
</tr>
</table>

---

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,spring,angular,ts,js,cs,dotnet,html,css&perline=10" alt="Languages & frameworks"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=docker,aws,linux,git,githubactions,mysql,postgres,vscode,idea&perline=9" alt="Tools & platforms"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Xilinx-Vivado%20%7C%20VIO-E01F27?style=for-the-badge&logo=xilinx&logoColor=white" alt="Xilinx"/>
  <img src="https://img.shields.io/badge/FPGA-Debug%20%26%20Validation-7C3AED?style=for-the-badge" alt="FPGA"/>
  <img src="https://img.shields.io/badge/LabVIEW-HMI%20%26%20Test-FFDB00?style=for-the-badge&labelColor=1F2937" alt="LabVIEW"/>
  <img src="https://img.shields.io/badge/RF-Radar%20%7C%20EW%20%7C%20Telecom-0284C7?style=for-the-badge" alt="RF"/>
  <img src="https://img.shields.io/badge/Standards-ECSS%20%7C%20MIL--STD--883-1E293B?style=for-the-badge" alt="Standards"/>
</p>

<details>
<summary><b>📋 Full skills matrix (click to expand)</b></summary>
<br/>

| Domain | Skills |
| :--- | :--- |
| **Test automation & instrumentation** | Python test benches, instrument control (signal generators, spectrum analyzers, power meters), calibration routines, Hardware-in-the-Loop, data logging & reporting |
| **Embedded / FPGA** | Xilinx Vivado, VIO live probing, firmware validation, low-level signal debugging |
| **RF & electronics** | RF chain design & build, attenuator / gain control, EMF measurement, prototype assembly, field testing |
| **HMI** | LabVIEW front panels for test equipment, Python GUIs, Angular web HMIs |
| **Backend** | Java 17+, Spring Boot, REST APIs, JWT / OAuth2, .NET, Clean Architecture |
| **Frontend** | Angular, TypeScript, HTML/CSS, accessible UI |
| **Data & DevOps** | SQL Server, PostgreSQL, MySQL, Docker, AWS, Git, CI/CD |
| **Quality & compliance** | ECSS, MIL-STD-883, traceable test procedures |

</details>

---

## 🚀 Featured work

<p align="center">
  <a href="https://github.com/pablomtecnologia/INDRARISE-Distribucion"><img height="130" src="https://github-readme-stats.vercel.app/api/pin/?username=pablomtecnologia&repo=INDRARISE-Distribucion&theme=tokyonight&hide_border=true&bg_color=020617" alt="INDRARISE-Distribucion"/></a>
  <a href="https://github.com/pablomtecnologia/Portfolio"><img height="130" src="https://github-readme-stats.vercel.app/api/pin/?username=pablomtecnologia&repo=Portfolio&theme=tokyonight&hide_border=true&bg_color=020617" alt="Portfolio"/></a>
  <br/>
  <a href="https://github.com/pablomtecnologia/pelones-cantabria"><img height="130" src="https://github-readme-stats.vercel.app/api/pin/?username=pablomtecnologia&repo=pelones-cantabria&theme=tokyonight&hide_border=true&bg_color=020617" alt="pelones-cantabria"/></a>
  <a href="https://github.com/pablomtecnologia/SPBASKET"><img height="130" src="https://github-readme-stats.vercel.app/api/pin/?username=pablomtecnologia&repo=SPBASKET&theme=tokyonight&hide_border=true&bg_color=020617" alt="SPBASKET"/></a>
</p>

| | Project | What it does | Stack |
| :---: | :--- | :--- | :--- |
| 📡 | **Radar test automation** · *Indra* | Automated measurement, calibration and parameter verification on radar hardware and lab instrumentation. | `Python` `FPGA` `Xilinx VIO` `HIL` |
| 🛡️ | **SkyBlock Counter-UAS** · *Arquimea* | Portable counter-drone system: electronics co-design, prototype build and field validation. | `RF` `Electronics` |
| 🏥 | **Hospital admin tools** · *Osakidetza* | Internal tools automating clinical-admin processes with sensitive-data protection. | `Java` `Spring Boot` `SQL` |
| 🌍 | **Public grants platform** · *Sodercan* | Official platform for public-grant applications in Cantabria, dynamic forms and secure flows. | `Angular` `.NET` `SQL Server` `OAuth2` |
| 🏀 | **FantasyBasket** | NBA fantasy simulator: live trading market, level-based gamification, Odoo ERP integration for reward redemption. | `Angular` `Spring Boot` `Odoo REST` `JWT` `Docker` `AWS` |
| 📚 | **Digital Library** | Online booking & lending with due-date control, biometric signature on returns and dynamic PDF receipts. | `Angular` `.NET` `SQL Server` `iText` |
| 🏀 | **SP Basket Pioneers** | Website for an inclusive basketball school, built and maintained since 2023 with an accessibility focus. | `HTML` `CSS` `Angular` |
| 🤝 | **Pelones Cantabria** | Website for the Pelones Cantabria association. | `JavaScript` |

---

## 📊 GitHub analytics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=pablomtecnologia&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=020617&rank_icon=github" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pablomtecnologia&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=020617" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=pablomtecnologia&theme=tokyonight&hide_border=true&background=020617&ring=22D3EE&fire=22D3EE&currStreakLabel=22D3EE" alt="Contribution streak"/>
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=pablomtecnologia&bg_color=020617&color=7DD3FC&line=22D3EE&point=E0F2FE&area=true&area_color=0369A1&hide_border=true&custom_title=Contribution%20signal%20%E2%80%94%20last%2031%20days" alt="Contribution activity graph"/>
</p>

<!-- Snake: generated by .github/workflows/snake.yml into the "output" branch -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pablomtecnologia/pablomtecnologia/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pablomtecnologia/pablomtecnologia/output/github-snake.svg"/>
    <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/pablomtecnologia/pablomtecnologia/output/github-snake-dark.svg"/>
  </picture>
</p>

---

## 🧭 How I work

<table>
<tr>
<td width="25%" align="center">🎯<br/><b>Measure first</b><br/><sub>If it isn't measured, it isn't validated.</sub></td>
<td width="25%" align="center">🤖<br/><b>Automate the boring</b><br/><sub>A test run twice becomes a script.</sub></td>
<td width="25%" align="center">📐<br/><b>Standards as design input</b><br/><sub>Compliance built in, not bolted on.</sub></td>
<td width="25%" align="center">🧱<br/><b>Clean architecture</b><br/><sub>Software the next engineer can own.</sub></td>
</tr>
</table>

---

## 🎓 Education

| | |
| :--- | :--- |
| 🎓 **B.Sc. Computer Engineering** | UDIMA · *in progress* |
| 💻 **HND Multiplatform App Development (DAM)** | 2023 – 2025 |
| 🌐 **HND Web App Development (DAW)** | |
| 🔌 **HND Electronic Maintenance** | 2021 – 2023 |
| ⚙️ **Industrial Electronics & Automation Engineering** | University of Cantabria · *partial* |
| 🔐 **Web Application Security (SAW)** | Specialisation |
| 🎹 **Elementary Piano Degree** | Conservatorio Jesús de Monasterio |

---

<details>
<summary><b>🇪🇸 Resumen en español</b></summary>
<br/>

Soy **Pablo Martínez Fernández**, ingeniero de software de automatización de pruebas y sistemas embebidos en **Indra** (Defensa y Radar). Desarrollo en Python la automatización de medida, calibración y validación de equipos radar y RF, depuro sobre FPGA con Xilinx VIO y construyo HMIs y plataformas web.

Vengo del hardware: más de 7 años pasando por **diseño y construcción RF** (Erzia/Hensoldt, Arquimea SkyBlock), **HMIs de medida en LabVIEW** y **desarrollo full stack** (Java, Spring Boot, Angular, .NET) para Osakidetza y el Gobierno de Cantabria. Estudio Ingeniería Informática en la UDIMA.

**Busco** proyectos donde el hardware crítico y el software bien hecho se encuentren: automatización de pruebas, HMI, sistemas embebidos y defensa/aeroespacial.

</details>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:22D3EE,40:0369A1,75:0B1E3F,100:020617&height=120&section=footer" alt=""/>
</p>
