<div align="center">

<img src="nextjs/public/logopng.png" alt="Todo app logo" height="112">

# ✅ Todo

**A task list that remembers. No account needed.**

### [Open todo.shez.app](https://todo.shez.app)

![Next.js latest](https://img.shields.io/badge/Next.js-latest-2e7d32?style=flat&labelColor=1b5e20&logo=nextdotjs&logoColor=white)
![React latest](https://img.shields.io/badge/React-latest-ed6c02?style=flat&labelColor=1b5e20&logo=react&logoColor=white)
![MUI latest](https://img.shields.io/badge/MUI-latest-0288d1?style=flat&labelColor=1b5e20&logo=mui&logoColor=white)
![Moment 2.29](https://img.shields.io/badge/Moment-2.29-2e7d32?style=flat&labelColor=1b5e20)
![Node 24](https://img.shields.io/badge/Node-24-ed6c02?style=flat&labelColor=1b5e20&logo=nodedotjs&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-0288d1?style=flat&labelColor=1b5e20)

</div>

### Today

- [x] Add a task, with the button or <kbd>Enter</kbd>
- [x] Tick it off
- [x] See how many are completed, incomplete and in total
- [x] Clear the completed tasks, or clear everything
- [x] Come back later and find the list still there
- [x] Switch between light and dark

### Still on the list

- [ ] Save edits to a task. You can change the text, but the change is lost when you refresh
- [ ] Remember the light or dark choice
- [ ] Unit and integration tests

| Light | Dark |
| :---: | :---: |
| <img src="nextjs/public/Screenshot1.png" alt="Todo app in light mode" width="380"> | <img src="nextjs/public/screenshot2.png" alt="Todo app in dark mode" width="380"> |

<sub>Screens from an earlier version. The live site looks a little different.</sub>

## Run it

The app is in the `nextjs` folder:

```bash
git clone https://github.com/mohamedshez/todo-app-nextjs.git
cd todo-app-nextjs/nextjs
npm install
npm run dev
```

Open <http://localhost:3000>.

| Command | What it does |
| --- | --- |
| `npm run build` | Builds the site and stamps it with the version from Git |
| `npm run start` | Serves the built site |
| `npm run prettier:check` | Checks the formatting |
| `npm run prettier:fix` | Fixes the formatting |

Most packages are set to `latest` and there is no lock file, so a fresh install can bring newer versions.

## Where your tasks live

```mermaid
flowchart LR
    I["You type a task"] --> A["src/App.js<br/>holds the list"]
    A <-->|"todo.list.app"| L[("Your browser's<br/>local storage")]
    A --> T["TodoList"] --> R["Todo<br/>one row each"]
```

Tasks stay in your browser and are never sent to a server. Clearing your browser data deletes them. The site uses Vercel Analytics to count visits.

## Notes from the build

This began as a front-end tech test, inspired by todo demos and tutorials online.

[The brief](README_REQUIREMENTS.md) · [Assumptions](ASSUMPTIONS.md) · [Decisions](DECISIONS.md) · [Design](DESIGN.md) · [Problems and solutions](PROBLEMS_SOLUTIONS.md) · [Code guide](AGENTS.md)

[MIT licence](nextjs/LICENSE.md) · See also [nextjs-todo-list](https://github.com/mohamedshez/nextjs-todo-list), with accounts and teams
