# Private Models-as-a-Service - A Practical Introduction with Red Hat AI

Workshop lab instructions built with [Docsify](https://docsify.js.org/).

## Running locally

To launch the docs site locally, ensure you have Node.js installed:

```bash
npm i -g docsify-cli@4.4.3
docsify serve ./docs
```

Open your browser to [http://localhost:3000](http://localhost:3000) to view the workshop instructions.

## Project structure

```
docs/
├── index.html              # Docsify entry point and configuration
├── README.md               # Home page content
├── _sidebar.md             # Navigation sidebar
├── .nojekyll               # Prevents GitHub Pages Jekyll processing
├── images/                 # All screenshots and diagrams
├── module-01-introduction.md
├── module-02-model.md
├── module-03-code.md
├── module-04-code.md
├── module-05-agentic.md
├── module-06-analytics.md
├── module-07-closing.md
└── module-08-resources.md
```

## Customizing lab variables

The docs site includes a form at the top of the page where workshop participants can enter their:

- **User Name** — assigned cluster user
- **Password** — lab password
- **Cluster Domain** — the `apps.*` portion of the OpenShift domain

These values are stored in browser localStorage and automatically substituted into the instructions wherever `<USER_NAME>`, `<PASSWORD>`, or `<CLUSTER_DOMAIN>` appear.

## Deployment

Changes pushed to `main` are automatically published to GitHub Pages via the `.github/workflows/gh-pages.yml` workflow.

## Contributing

Edit the Markdown files in the `docs/` directory. The site will automatically reflect changes on the next push to `main`.
