# CPCC Computer Science Club Portal

**Projects. People. Ideas. Technology.**

The digital platform for the CPCC Computer Science Club — bringing the club's community, projects, and activities together in one place.

CPCC Computer Science Club Portal is a student-built platform designed to bring the club's community, projects, and activities together in one place. We want to make it easier for students to discover the club, meet other people who are into tech, share what they're building, and find ways to get involved.

We're starting small, building the first version together, and leaving room for more club members to jump in as the project grows.

> This is a student-led project created to support the CPCC Computer Science Club. The use of the CPCC name does not imply institutional endorsement.

## What we're building

The goal is to create one platform with two connected sides:

### 🌐 Public website

A welcoming place where students and visitors can:

- **Discover the club** — learn what we do, what we're about, and how to get involved.
- **Explore projects** — check out apps, experiments, research, and other work built by club members.
- **Meet the members** — browse member profiles, interests, skills, and project contributions.
- **Find events** — see upcoming meetings, workshops, demos, hackathons, and club announcements.
- **Join the community** — submit an interest form and learn about the next steps.

### 🔐 Admin dashboard

A private area for authorized club leaders and admins to manage the platform:

- Review and manage membership applications.
- Create and update member profiles.
- Publish and organize projects.
- Manage events and announcements.
- Assign roles and permissions.
- Keep club information current as leadership changes.

The admin experience should be simple to use and secure. It should also make leadership handoff easy, so future club members can take over without having to rebuild everything.

## Tech stack

- Backend: Python + FastAPI
- Database: SQLite (Python's built-in `sqlite3` module)
- Frontend: React + TypeScript (Vite)
- Hosting: Netlab VM, subject to approval

Keep it simple. Add dependencies only when we need them. AI helps us plan, learn, build, and review; Quinton gets hands-on coding experience.

## Project roadmap

We'll build this in stages, keeping the first release focused and useful.

### Phase 1 — Launch the foundation

- Public club website and core information.
- Projects showcase.
- Member directory and profiles.
- Join / interest form.
- Admin login and role-based dashboard.
- Basic management for members, projects, events, and announcements.

### Phase 2 — Build the community

- Member accounts and self-managed profiles.
- Project teams and collaboration details.
- Event registration and updates.
- Member-only resources and announcements.
- Better notifications and activity tracking.

### Phase 3 — Grow the platform

- GitHub integration for project repositories and contributions.
- Rich project demos, videos, and documentation.
- Team collaboration spaces.
- Community highlights and contribution recognition.
- New features proposed and built by club members.

## Built by students, for students

This project starts with two club members, Orlando and Quinton Tapp, and is intended to become a collaborative effort across the Computer Science Club.

You don't need to be an expert to contribute. Whether you're into frontend, backend, UI/UX, AI, data, cybersecurity, documentation, or testing, there's room to learn and make something useful together.

As the club grows, project ownership and admin responsibilities should be transferable to future club leaders and contributors.

## How we organize work

We're using **GitHub Issues** as our shared to-do list. We don't need a separate project-management tool or board right now. Each issue is one piece of work, such as a feature, bug, improvement, question, or idea.

**New to GitHub? No problem.** You don't need to know everything to get started.

### 1. Find something to work on

- Open the repository's [Issues](../../issues) tab.
- Choose **Open** to see tasks that still need work.
- Open an issue and read its description. It explains what we're trying to do and what "done" should look like.
- If something is unclear, ask a question in the issue's comments.

### 2. Let the team know

Before starting, leave a comment such as **"I'd like to work on this."** This helps everyone avoid working on the same task by accident. If you're not sure whether a task is right for you, ask — we can break it into smaller steps.

### 3. Make your changes

- Create a separate branch for your work. A branch is simply a safe place to make changes without editing `main` directly.
- Make small, focused changes related to the issue.
- Test your work and ask for help when you need it.
- Don't commit passwords, API keys, or private student information.

If you have write access to this repository, create your branch here. If you don't, you can fork the repository and open a pull request from your fork.

### 4. Open a pull request

A **pull request (PR)** is how you share your changes so someone else can review them before they're added to the project.

- Open a pull request and explain what you changed.
- Include the issue number in the PR description, for example: `Closes #2`.
- Wait for feedback, make any requested updates, and get approval before merging.

**Important:** Don't push directly to `main`. We use branches and pull requests so changes can be reviewed and the main version stays stable.

### A few GitHub words, in plain English

| Term | What it means |
|---|---|
| **Issue** | A task, bug, idea, or question we want to track. |
| **Comment** | A message or question inside an issue or pull request. |
| **Branch** | Your own workspace for making code changes safely. |
| **Commit** | A saved set of changes. |
| **Pull request (PR)** | A request to review and add your changes to the project. |
| **Merge** | Adding approved changes to the main branch. |
| **main** | The shared, stable version of the project. |

You can learn GitHub as you go. Start with one small issue, ask questions, and build from there. We're here to learn together.

For larger changes, let's discuss the idea in an issue first so we can keep the project aligned and avoid duplicated work.

## Development status

**Current stage: Project setup and planning.**

The repository is ready. We are keeping the stack small and using four main issues to track the initial release.

## A few ground rules

- Keep the platform welcoming, accessible, and easy to use.
- Give credit to the people who build and maintain things.
- Protect member privacy. Never commit passwords, API keys, private contact details, or sensitive student information.
- Use clear issues, small pull requests, and helpful documentation.
- Build for the next group of students too, not just the current team.

## What's next?

Follow the four main issues: [hosting approval](../../issues/1), [development setup](../../issues/2), [build the portal](../../issues/5), and [deployment](../../issues/4). Create new issues only for meaningful work that needs its own tracking.

**Let's build something the CPCC tech community can be proud of.**
