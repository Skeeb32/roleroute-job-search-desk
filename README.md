<h1 align="center">↗ RoleRoute</h1>

<p align="center">
  <strong>Make the job search feel less scattered.</strong><br>
  A local-first Indeed search desk for building focused searches and tracking the roles you choose.
</p>

<p align="center">
  <a href="https://github.com/Skeeb32/roleroute-job-search-desk"><img src="https://img.shields.io/github/stars/Skeeb32/roleroute-job-search-desk?style=for-the-badge&logo=github&label=stars" alt="GitHub stars"></a>
  <a href="https://github.com/Skeeb32/roleroute-job-search-desk/fork"><img src="https://img.shields.io/github/forks/Skeeb32/roleroute-job-search-desk?style=for-the-badge&logo=github&label=forks" alt="GitHub forks"></a>
  <a href="https://github.com/Skeeb32/roleroute-job-search-desk/issues"><img src="https://img.shields.io/github/issues/Skeeb32/roleroute-job-search-desk?style=for-the-badge&logo=github&label=issues" alt="Open issues"></a>
  <img src="https://img.shields.io/github/last-commit/Skeeb32/roleroute-job-search-desk?style=for-the-badge&label=updated" alt="Latest commit">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Vanilla_JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/No_build_step-365EE8?style=flat-square" alt="No build step">
</p>

<p align="center">
  <a href="#quick-start">Run it locally</a> ·
  <a href="#how-it-works">See how it works</a> ·
  <a href="#contributing">Contribute</a>
</p>

> Search on Indeed. Keep your shortlist and application progress in one private, browser-based workspace.

**No hosted demo yet:** RoleRoute is a static app. Start it locally in seconds with Python 3; no package install, account, API key, or build command is required.

## Why RoleRoute?

A job search can scatter role links, notes, and follow-ups across tabs and documents. RoleRoute gives that work a small, focused home: build an Indeed search, add the listings you choose, and track what happens next.

The app deliberately keeps the searcher in control. It opens Indeed search pages and records job details that you enter yourself. It does not scrape listings, connect to an Indeed account, or submit applications.

## What you can do

| Explore | Organize | Keep your data portable |
| --- | --- | --- |
| Build Indeed searches from keywords, location, remote preference, posting age, and radius. | Save search shortcuts and rerun them later. | Keep saved searches and roles in this browser with `localStorage`. |
| Add a listing URL with title, company, location, salary, and notes. | Track roles as **Interested**, **Preparing**, **Applied**, **Interviewing**, or **Closed**. | Export a JSON backup or a CSV of tracked roles. |
| Open each selected listing on Indeed in a new tab. | Filter the pipeline and see counts for review, applied, and interview stages. | Clear the stored data from the settings view. |

## How it works

```mermaid
flowchart LR
    A[Search filters] --> B[Build Indeed search URL]
    B --> C[Indeed results open in a new tab]
    C -->|You choose a listing| D[Enter its details in RoleRoute]
    D --> E[Job pipeline]
    E <--> F[(Browser localStorage)]
    E --> G[JSON backup]
    E --> H[CSV export]
```

### Architecture at a glance

| Part | Implementation |
| --- | --- |
| App entry point | [`index.html`](index.html) with inline CSS and JavaScript |
| UI | Semantic HTML, responsive CSS, and browser-native `<dialog>` |
| Search | `URLSearchParams` builds an Indeed search URL from the form values |
| State | One browser `localStorage` record under the `roleroute-v1` key |
| Export | Browser `Blob` URLs generate JSON and CSV downloads |
| Dependencies / build | None |
| Backend / account connection | None |

## Quick start

### Prerequisites

- A current browser with JavaScript enabled
- Python 3 for the optional local web server
- Git if you are cloning the repository

No Node.js, `npm install`, environment variables, API keys, or account setup are needed.

### Run locally

```bash
git clone https://github.com/Skeeb32/roleroute-job-search-desk.git
cd roleroute-job-search-desk
python3 -m http.server 8000
```

Open **http://localhost:8000** in your browser. You can also open `index.html` directly, but the local server is the recommended way to run it.

### Everyday workflow

1. Enter a role or skill, location, date range, and distance. Choose the remote or hybrid options if they fit your search.
2. Select **Open results on Indeed**. Indeed opens in a new tab with the search terms and filters in the URL.
3. Save searches you expect to reuse.
4. When you find a role worth tracking, choose **Add a role** and enter its listing URL and details.
5. Update its status as your application progresses. Export a JSON backup or CSV when useful.

## Data and application boundaries

- **Searches and tracked roles stay in this browser.** They are stored in `localStorage` on this device and are not synced between browsers or devices.
- **Search terms go to Indeed when you open a search.** RoleRoute creates a public Indeed URL; Indeed receives the query when that page loads.
- **Your Indeed credentials are not needed.** Do not put passwords or sensitive personal information in notes.
- **Nothing is auto-submitted.** RoleRoute does not read Indeed pages or control an Indeed session. Indeed's [August 2026 update](https://www.indeed.com/news/releases/indeed-tests-apply-for-me-job-search) says its automatic Apply For Me mode was paused while it develops a review-before-submit mode. Check Indeed for current beta availability.
- **Browser storage is local, not encrypted.** Clearing this browser's site data removes saved searches and roles. Export a backup first if you need to keep them.

## For engineers and recruiters

RoleRoute is a compact example of a usable, dependency-free browser tool. Its implementation demonstrates:

- Responsive layout with CSS grid, breakpoints, and small interaction transitions.
- Client-side state modeling for saved searches and a status-based job pipeline.
- URL construction with `URLSearchParams` and client-side JSON / CSV downloads.
- Defensive rendering: user-entered text is escaped before it is inserted into job cards, and listing links are restricted to `http:` or `https:` URLs.
- Clear product boundaries around third-party search, local data, and application submission.

The current implementation is intentionally small: the interface, styles, and application logic live together in one `index.html` file. There is no server-side processing or external service credential to configure.

## Testing

There is no automated test suite or CI workflow in this repository yet. For a quick manual smoke check in a browser:

1. Open the app and run an Indeed search.
2. Save a search, refresh the app, and rerun it from **Saved searches**.
3. Add a role with a valid HTTP or HTTPS URL, then change its status.
4. Refresh and confirm the role remains in the pipeline.
5. Export the JSON backup and CSV, then try the clear-data action if you want to reset the browser state.

## Build and deployment

There is no build step. The repository is already a static site with `index.html` at its root.

To publish it with GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub will publish the static files after the Pages build completes. See [GitHub's publishing-source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). **Pages is not configured in this repository yet, so no live demo URL is available.**

## Roadmap

The items below are ideas for future work; they are not implemented yet.

- [ ] Import a previously exported JSON backup.
- [ ] Edit a role's saved details after adding it.
- [ ] Add browser-level smoke tests and a CI check.
- [ ] Add optional follow-up reminders without sending or submitting anything automatically.

## Contributing

Ideas, bug reports, and focused pull requests are welcome.

1. Open an [issue](https://github.com/Skeeb32/roleroute-job-search-desk/issues) for a larger change so its scope is clear.
2. Fork the repository and create a branch: `git checkout -b improve/search-workflow`.
3. Make a focused change in `index.html` or `README.md`.
4. Run the manual browser smoke check above and describe what you checked in the pull request.
5. Include screenshots for visible UI changes when you can.

Keep the app dependency-free unless a change makes a strong case for a dependency. Do not add scraping, credential collection, or automated Indeed application submission.

**License:** No `LICENSE` file is present yet; licensing has not been specified.

## Help it grow

If RoleRoute would make your search easier, give the repository a ⭐, fork it, try it locally, or open an issue with an idea. Contributions that make the workflow clearer, safer, and more useful are especially welcome.

<p align="center">
  <a href="https://github.com/Skeeb32/roleroute-job-search-desk">⭐ Star the project</a> ·
  <a href="https://github.com/Skeeb32/roleroute-job-search-desk/fork">🍴 Fork it</a> ·
  <a href="https://github.com/Skeeb32/roleroute-job-search-desk/issues/new">💬 Share feedback</a>
</p>

<p align="center"><sub>RoleRoute is an independent project and is not affiliated with Indeed.</sub></p>
