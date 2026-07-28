# Portfolio v37

## Week 7 - GitHub Repositories Integration

This update adds a live "Open Source & Code" section that fetches my public repositories directly from the GitHub API (`api.github.com/users/han-ari/repos`) instead of using hardcoded placeholder data. 
New repos I push to GitHub will appear on the site automatically with no manual edits required.

## Live Site
[View Portolio on GitHub Pages](https://han-ari.github.io/Portfolio/)

**How it works:**
- `fetchRepos(username)` - async fetch against the GitHub REST API, checks `response.ok` and throws a descriptive error if the request fails.
- `repoCard(repo)` - template function that returns one repo's HTML, safely handling a `null` description or language.
- `renderRepos(repos)` - renders all repo cards into the page, or shows an empty-state message if there are none.
- `initRepos()` - ties it together with `try / catch / finally`, showing a loading indicator during the fetch and hiding it once it's done (success or failure).

**Styling:**
Repo rows reuse my existing `.item-row` list styling so they match the rest of the site with the same borders, spacing, and hover behaviour as other list-style content, with an added language badge and star count.

## Screenshot
![Repositories section](repo.png)

## Reflection
This was my first time fetching live data from an external API rather than using data I wrote myself. The trickiest part was making sure the UI still looked intentional even when the data was incomplete. For example, some repos don't have a description or a detected language, so I had to handle those `null` cases explicitly rather than letting "null" show up as text on the page.
