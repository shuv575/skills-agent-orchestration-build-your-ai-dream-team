# Project Pulse Implementation Plan

## Summary

Build Mona's Project Pulse as a small static dashboard that presents project cards with clear ownership, status, recent activity, and priority information. Keep the implementation data-driven and runnable through VS Code.

## Ordered implementation steps

1. Create `app/project-data.json` with a top-level `projects` array.
   - Each project must include `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Use a small set of deterministic example projects that can be rendered consistently.

2. Create `app/index.html` for the dashboard structure.
   - Use the exact title `Project Pulse`.
   - Include a `.dashboard` container and visible project cards.
   - Use the `project-card` class for every project card.
   - Reference `styles.css` and `project-data.json`.
   - Render project status, `recentActivity`, and priority in the UI.
   - Include accessible markup and readable headings.

3. Create `app/styles.css` for the dashboard presentation.
   - Style `.dashboard` and `.project-card`.
   - Use `border-radius`, `box-shadow`, readable spacing, contrast, and responsive layout.
   - Style status badges and priority treatments consistently.

4. Create `.vscode/launch.json` for the dashboard preview.
   - Name the configuration `Run Project Pulse Dashboard`.
   - Serve from `${workspaceFolder}/app`.
   - Run `python3 -m http.server 5500`.
   - Open `http://localhost:%s/index.html` through `serverReadyAction`.
   - Use strict JSON with no comments.

5. Run validation for the full dashboard and create the final handoff after implementation.

## File assignments

- **Designer:** `app/index.html` and `app/styles.css`
  - Owns information hierarchy, markup structure, accessibility, visual polish, card layout, status/priority treatments, and responsive behavior.
- **Coder:** `app/project-data.json`, `app/index.html`, `app/styles.css`, and `.vscode/launch.json`
  - Owns deterministic data shape, client-side rendering, file references, JSON validity, and launch configuration.
- **Orchestrator:** reviews the integrated result and assigns or resolves overlapping work.
- **Planner:** this plan and the dependency/validation decisions.

## Dependencies

- `app/project-data.json` must define the data shape before JavaScript rendering is finalized.
- `app/index.html` depends on the project fields and should reference `app/styles.css` and `app/project-data.json`.
- `app/styles.css` depends on the markup and project-card hooks in `app/index.html`.
- `.vscode/launch.json` depends on the final app location and `app/index.html` serving target.
- The final handoff depends on successful review of all app files and launch configuration.

## Parallel work decisions

The Designer and Coder may work in parallel only when their scopes do not overlap:

- The Designer may first define the layout and styling approach for `app/styles.css` while the Coder prepares `app/project-data.json`.
- The Coder should finalize `app/index.html` after the data fields and markup hooks are agreed.
- Avoid parallel edits to `app/index.html` or `app/styles.css`; integrate those files sequentially.
- Create `.vscode/launch.json` after confirming the app entry file and launch directory.

## Validation expectations

- `app/index.html` exists and contains the exact title `Project Pulse`.
- `app/index.html` references `styles.css` and `project-data.json`.
- `app/index.html` renders project cards using the `project-card` class.
- The UI visibly includes status, `recentActivity`, and priority values.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive layout rules.
- `app/project-data.json` parses as JSON and contains a top-level `projects` array.
- Every project in `app/project-data.json` includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` parses as strict JSON and contains `Run Project Pulse Dashboard`.
- The launch configuration uses `cwd` `${workspaceFolder}/app`, serves on port 5500, and opens `http://localhost:%s/index.html`.
- Starting the launch configuration shows the dashboard, not a directory listing.

## Edge cases

- An empty or malformed projects array should not prevent the page structure from rendering.
- Missing optional visual assets should not be assumed.
- Long project names and activity text should remain readable through wrapping or spacing rules.
- Status and priority values should have readable text labels and sufficient contrast.
- The static app should work from a local HTTP server without a build step.

## Open questions

- How many sample projects should the final dashboard display?
- Should project status and priority use fixed sample values or remain fully editable data-driven values?
