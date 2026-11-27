# RoleRoute — software engineer job search desk

A small, single-page Indeed search and application tracker. It runs in your browser and has no server or account connection.

## Open it

Open `index.html` in a current browser. If you prefer to serve it locally, run this command from this folder:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## What it does

- Builds Indeed search links from job keywords, location, remote preference, date, and distance filters.
- Saves search shortcuts in this browser.
- Lets you add Indeed listings to a local pipeline, add notes, and track status.
- Exports the saved data as JSON or role data as CSV.

All saved information uses browser `localStorage` on this device. Clearing browser site data will remove it; use Export backup to keep a copy.

## Application submission

This helper does not scrape Indeed listings, control an Indeed session, or submit applications. Indeed's [August 2026 update](https://www.indeed.com/news/releases/indeed-tests-apply-for-me-job-search) says it paused Apply For Me's automatic-submission mode while it develops a review-before-submit mode. The beta is limited, and availability depends on your Indeed account. There is no public job-seeker API for this helper to activate the beta. Indeed's [Terms of Service](https://www.indeed.com/legal?hl=en_US) prohibit automated access and application submission outside tools it explicitly offers or has approved.
