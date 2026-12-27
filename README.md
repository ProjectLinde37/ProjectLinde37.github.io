# ProjectLinde37.github.io

Global landing page and repository overview for **ProjectLinde37**, hosted on GitHub Pages.

## Features

- **Live Repository Overview**: Fetches all public repositories for `ProjectLinde37` from the GitHub REST API and displays them in a responsive card grid with primary language indicator, star/fork counts, and last-updated date.
- **Search & Sort**: Filter repositories live by name, description, or language, and sort by recently updated (default), stars, or name.
- **Repository Detail View (`#repo/<name>`)**: Client-side hash routing showing full repository metadata (description, language, stars, forks, open issues, created/updated dates, GitHub link, and homepage/live site link when available) plus a rendered README introduction preview.
- **Theme & Error Handling**: Automatic dark/light theme support with manual toggle, skeleton loading states, short-lived session caching, and clear feedback for API errors or rate limits.
- **Zero Dependencies**: Built with vanilla HTML, CSS, and JavaScript — no build tools or external frameworks required.
