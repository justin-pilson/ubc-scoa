# SCOA website

This folder is the whole website for the Supply Chain & Operations Association at UBC Sauder.
There's nothing to install and no build step. Vercel just serves these files as they are.

## Put it online

1. Make a new GitHub repository and upload everything inside this folder. `index.html` should sit at the top level of the repository, not inside another folder.
2. In Vercel, click **Add New**, then **Project**, and pick that repository.
3. Leave every setting as it is (Framework Preset: Other, no build command, no output directory) and click **Deploy**.
4. From then on, whenever a file changes on GitHub, Vercel puts the new version live by itself.

The pages are:

| Address | Page |
|---|---|
| `/` | Home |
| `/events` | Events |
| `/team` | Team |
| `/careers` | Careers (route planner and all 36 role pages) |

## What's in here

| File or folder | What it is |
|---|---|
| `index.html`, `events.html`, `team.html`, `careers.html` | One file per page. |
| `css/` | How each page looks. |
| `js/` | What each page shows and how it behaves: the wording, events, team and career data. |
| `images/team/` | Exec photos, named after each person. To swap a photo, replace the file with a new one of the same name. |
| `images/logos/` | Company logos for the "where our execs are working" strip on the home page. |
| `fonts/` | The Seasons and Avenir, the same fonts as the design. The Seasons is the free demo version, which is fine for showing the site around but needs a web license before the site goes public. |
| `vendor/` | Two small free libraries the pages run on (Preact and htm, licenses included). Leave these alone. |
| `vercel.json` | Tells Vercel to use short addresses like `/events` instead of `/events.html`. |
| `404.html` | The page people see if they type an address that doesn't exist. |
| `favicon.svg` | The little SCOA logo in the browser tab. |

## Links that still need real addresses

These go nowhere yet. They're marked with a `#` in the files.

- **Home:** the "Learn more about us" button (waiting on the About page).
- **Home and Events:** the sign-up links for Study with SCOA: COMM 204 and the Labatt Breweries Facility Tour. Events also has Supply Chain Symposium, Industry Connect and The Critical Path.

## Making changes

The easiest way: keep editing the design, then ask Claude for a fresh copy of this folder and replace the files on GitHub.

For a quick wording fix: open the page's file in `js/`, use find (Ctrl+F or Cmd+F) to locate the words, change them, and save.
