# walle

Just like Wall.E collecting random objects, this repo is a home for my random projects, some driven by curiosity and some for fun.

The root [`index.html`](./index.html) is the parent landing page displaying cards for each project, ready to host directly on **Cloudflare Pages** (with **Cloudflare D1** free tier for projects that need a database).

## Projects

| ID | Project | Description |
| :--- | :--- | :--- |
| `WALLE-001` | [Capture the Bull](./walle-001-capture-the-bull/README.md) | Traditional South Asian 5×5 Alquerque hunt game with 1 Bull (Classic) and 2 Bulls (Bagh Guti) modes, local AI, and Web Audio SFX. |

## Adding a Project

1. Create a folder named `walle-XXX-<slug>/` containing its entry `index.html` and a short `README.md`.
2. Add a matching card entry to the `PROJECTS` array in [`index.html`](./index.html).
3. Update the table above.

> Once the collection grows past 10 projects, we'll introduce categories and filtering on the parent page.
