# Roots

Roots is a mobile-first demo that helps newcomers figure out what to do after moving to Berlin. It uses John’s example to show how a settling-in plan can turn housing, paperwork, and everyday tasks into a clear sequence of next steps.

[Open the live demo](https://tryroots.vercel.app/)

## How the demo works

1. **Start with John’s plan.** John has moved to Berlin for work and can register at his current apartment. The plan highlights his next relevant action and links directly to the task.
2. **Explore the map.** Select an area to see its tasks and their status.
3. **Open an individual task.** Tasks with guidance include a short explanation, a **What to prepare** checklist, and links to official guidance where available. Supported tasks let you save a date or update your progress.

The seven map categories are **Administration**, **Home**, **Health**, **Money**, **Visa & Residence**, **Family**, and **Life & Culture**. Family includes topics for partners, marriage, and children.

Orange marks an urgent action John can take. When he is waiting for a housing reply or his Tax ID letter, the plan can suggest another available step. A check on the map means all tracked tasks in that category are complete. Topics still being written show **Coming Soon** when opened and are excluded from progress and priorities.

## Run locally

From the repository root, run:

```sh
python3 -m http.server 8080 --directory dist
```

Open [http://localhost:8080](http://localhost:8080). The demo uses static HTML, CSS, and JavaScript. Python is only needed for the local server.

## Project structure

| File | Purpose |
| --- | --- |
| `dist/index.html` | Page layout and John’s introduction |
| `dist/app.js` | Categories, task content, navigation, priorities, and saved progress |
| `dist/style.css` | Visual styles and responsive layouts |
| `vercel.json` | Configures Vercel to serve `dist` without a build step |

## Demo progress and scope

Progress is saved in the current browser using local storage. Local development, Vercel previews, and production each have separate progress. Use **Reset demo** at the bottom of the page to restore John’s starting scenario.

The demo follows one example profile and has no account system or cross-device sync. Saved reminders appear in the plan as in-app reminders. The app does not send notifications.

## Preview and deployment

The production site at [tryroots.vercel.app](https://tryroots.vercel.app/) deploys automatically from `main`.

1. Make changes on a feature branch.
2. Open a pull request targeting `main` and review the Vercel preview.
3. Before merging, check the map on mobile, the path from category to task and back, and how the next action changes when a task is completed or waiting.
4. Merge after the changes are approved. Once Vercel reports that the production deployment is ready, verify the live site.
