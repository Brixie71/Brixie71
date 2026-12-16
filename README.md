# Hi, I'm Jhon Brix

**Full-Stack Web Developer** · **Manual Software Tester**

I build web applications with Laravel and React — and I break them (gently) with well-written test cases before anyone else gets to.

---

## About Me

- Full-stack web developer: **Laravel (PHP)** on the backend, **ReactJS** on the frontend
- Strong foundation in **HTML, CSS and JavaScript** for clean, responsive interfaces
- Backend services and tooling with **Node.js**
- Data layer built on **PostgreSQL** and **MySQL**, with **Redis** for caching and sessions
- Ships and runs apps in **Docker** and **Podman** containers for reproducible environments
- Hands-on experience in **Manual Software Testing** and **test case design** — I care about how software fails, not just how it works
- Lifelong learner in Computer Science, growing one project at a time

---

## Tech Stack

### Languages

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white)

### Frameworks & Runtime

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)

### Databases & Caching

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)

### Containers & Tooling

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white)

---

## Manual Software Testing & Test Cases

Testing is where the developer meets the user. I design and run manual test passes for web applications, and I built TestOps to manage exactly that workflow — from test suites and test cases down to executions, results and defects.

| QA Practice | What I actually do |
| --- | --- |
| **Test Case Design** | Write clear, step-by-step test cases with preconditions, test data, expected results and priority |
| **Manual Execution** | Run functional, smoke and regression test passes on web features before release |
| **Defect Reporting** | Log reproducible bugs with exact steps, screenshots, severity and environment details |

![Manual Testing](https://img.shields.io/badge/Manual_Testing-Hands_on-7aa2f7?style=flat-square)
![Test Cases](https://img.shields.io/badge/Test_Cases-Written_%26_Executed-9ece6a?style=flat-square)
![Bug Reporting](https://img.shields.io/badge/Bug_Reporting-Steps_%2B_Screenshots-bb9af7?style=flat-square)
![Regression & Smoke](https://img.shields.io/badge/Regression_%26_Smoke-Tested-e0af68?style=flat-square)

---

## Projects

A few things I have built. Full list at [github.com/Brixie71?tab=repositories](https://github.com/Brixie71?tab=repositories).

| Project | What it is |
| --- | --- |
| **[TestOps](https://github.com/Brixie71/TestOps)** | Laravel-based testing management platform — projects, test suites, test cases, executions, results and defects, with role-based access control |
| **[RBAC-UAC](https://github.com/Brixie71/RBAC-UAC)** | Role-based access control and user access management, built with PHP |
| **[PFIMS](https://github.com/Brixie71/Personal-Financial-Management-System-PFIMS-)** | Personal Financial Management System built with Laravel (Blade) |
| **[AI-Calendar](https://github.com/Brixie71/AI-Calendar)** | AI-assisted calendar for tracking business objectives, tasks and deadlines |
| **[myPortfolio](https://github.com/Brixie71/myPortfolio)** | My personal portfolio site, built with JavaScript |
| **[PRMSRemastered](https://github.com/Brixie71/PRMSRemastered)** | Police Record Management System, remastered in Java |

---

## GitHub Stats

<table>
  <tr>
    <td>
      <img src="https://github-readme-stats.vercel.app/api?username=Brixie71&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="Jhon Brix GitHub stats" width="495"/>
    </td>
    <td>
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Brixie71&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" width="320"/>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Brixie71&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Brixie71&theme=tokyonight&no-frame=true&column=7" alt="GitHub trophies" width="100%"/>
</p>

---

## Contribution Snake

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Brixie71/Brixie71/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Brixie71/Brixie71/output/github-snake.svg" />
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/Brixie71/Brixie71/output/github-snake.svg" />
  </picture>
</p>

<details>
<summary><b>Snake setup (one-time, enable the animation above)</b></summary>

The snake is generated by a GitHub Action that runs in your profile repo (`Brixie71/Brixie71`). Add this file as `.github/workflows/snake.yml`, run it once from the **Actions** tab, and the images will appear on the `output` branch:

```yaml
name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"   # runs daily
  workflow_dispatch:       # allows manual runs

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk@v3
        with:
          github_user_name: Brixie71
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

</details>
