# Project Pulse dashboard implementation plan

## Goal and repository requirements
Build Mona's lightweight, static Project Pulse dashboard for contributors. It should make project ownership, status, recent activity, priority or risk, and a short contributor-friendly summary easy to scan. Use the existing requirements in `.github/project-pulse-brief.md` and `.github/steps/3-step.md`; avoid adding a framework or build system unless implementation demonstrates a need.

The brief requires `app/index.html`, `app/styles.css`, and `app/project-data.json`, with a top-level `projects` array. Every project must include `name`, `owner`, `status`, `recentActivity`, and `priority`. The brief also requests a short summary, so include a `summary` field for each project. Step 3 requires the exact page title `Project Pulse`, visible project cards, `.dashboard` and `.project-card` CSS hooks, responsive polished card styling with `border-radius` and `box-shadow`, and a VS Code launch configuration named `Run Project Pulse Dashboard`. It specifies serving with `python3 -m http.server 5500` and opening `http://localhost:%s/index.html`. The Coder agent's instructions require strict JSON and `cwd` `${workspaceFolder}/app` so the opened page is the dashboard, not a directory listing. The Step 3 workflow checks the required files, key references/content, and JSON parsing; those checks do not prove the app runs.

## Roles and file assignments
- **Planner:** Research requirements and produce this plan; no implementation files.
- **Orchestrator:** Assign non-overlapping scopes, manage phases and dependencies, integrate and verify the outcome.
- **Designer:** Define visual hierarchy, card layout/content order, status and priority treatments, accessibility, responsive behavior, and visual direction. Provide guidance before frontend integration; do not edit Coder-owned files unless explicitly reassigned.
- **Coder:** Owns implementation and validation of all four deliverables:
  - `app/index.html` — exact title, accessible page structure, stylesheet/data references, render cards and all required project fields including summary, plus loading, empty, and fetch-error states.
  - `app/styles.css` — polished responsive styling, readable spacing/contrast, status/priority treatments, and `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
  - `app/project-data.json` — valid JSON with representative project entries and all required fields plus `summary`.
  - `.vscode/launch.json` — strict JSON configuration named `Run Project Pulse Dashboard`, serving from `${workspaceFolder}/app` via `python3 -m http.server 5500` and opening `http://localhost:%s/index.html`.

## Ordered phases, dependencies, and parallel work
1. **Designer direction + Coder setup (parallel):** Designer provides layout/accessibility/responsive guidance. In parallel, Coder creates `app/project-data.json` using the brief's data shape and `.vscode/launch.json` using the launch requirements. These scopes do not overlap; both use requirements already established in the repository.
2. **Frontend integration (sequential):** After the data shape and Designer direction are available, Coder implements `app/index.html` and `app/styles.css`. The renderer depends on the JSON schema; the final visual implementation depends on the design guidance. Render values as text rather than injecting strings as HTML.
3. **Integration and verification:** Orchestrator confirms the four artifacts agree, runs available checks, and resolves mismatches. Launch/visual verification follows creation of all app files.

Designer may work in parallel with the initial data and launch setup, but should not edit Coder-owned implementation files concurrently. HTML/CSS integration should wait for the data shape and design recommendations. No dependencies are required between creating the data file and launch configuration.

## Edge cases and risks
- Handle an empty `projects` array, failed JSON fetch, and missing or blank display values without leaving a blank or misleading dashboard.
- Long project names or activity text must wrap without breaking cards; status/priority treatments need sufficient contrast and should not rely on color alone.
- Fetching JSON requires serving over HTTP; opening `index.html` directly with `file://` may fail. Port 5500 may already be occupied, and local VS Code support for the chosen server launch type should be confirmed.
- The workflow's static keyphrase and JSON checks do not validate rendering, responsive behavior, or browser errors.

## Validation expectations
- Run `python3 -m json.tool app/project-data.json >/dev/null` and `python3 -m json.tool .vscode/launch.json >/dev/null`.
- Confirm `app/index.html` contains the exact title, stylesheet and data references, card rendering, and displays `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary` from the data.
- Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive rules.
- Check `.vscode/launch.json` has the required launch name, working directory, server command, and URL target.
- Run the repository's Step 3 workflow checks where available. Then launch the configuration in VS Code and inspect the rendered page, console/network errors, narrow-screen layout, and empty/fetch-error behavior. Stop the preview server afterward.

## Open questions
- Should the Coder use representative sample projects or wait for Mona's real project names and values?
- Is there a preferred brand palette, or should the Designer choose a neutral palette?
- Which VS Code debugger/extension support is available for launching the specified Python HTTP server?
