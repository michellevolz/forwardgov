# ForwardGov site

Two files run the whole site:

- `index.html`: the page (design, newsletter section, about copy).
- `companies.csv`: The List. One row per company. Edit it in Excel, Google Sheets or GitHub's web editor, and the site updates on the next deploy.

## Editing The List

Columns in `companies.csv`:

| Column | What goes in it |
|---|---|
| name | Company name |
| section | `startup` (The List) or `mission` (Mission employers) |
| category | Any label. New labels become new filter chips automatically |
| description | One line, plain language |
| location | City, state (optional) |
| stage | e.g. `Series A (May 2026)` (optional) |
| website | Full URL starting with https:// |
| careers | Full careers page URL. If filled, the button says "See open roles" instead of "Visit website" |
| disclosure | Optional note shown on the card (leave blank) |

To remove a company, delete its row. To add one, add a row. Save as CSV (UTF-8).

## Launch settings

At the top of the script near the bottom of `index.html`:

- `SUBSTACK = 'https://forwardgov.substack.com'` turns on the real Substack signup box.
- `CONTACT = 'hello@forwardgov.com'` shows a contact email in the footer.
- `SUGGEST = 'https://forms.gle/...'` turns on the "Suggest a company" links.
- The look is set on the first line: `<html lang="en" data-look="civic">` (also `editorial` or `notepad`).

## Recommended hosting: GitHub Pages (free)

1. Create a GitHub repo (e.g. `forwardgov-site`) and upload these files.
2. Settings > Pages > Deploy from branch `main`, folder `/`.
3. Custom domain: enter `forwardgov.com`, then at your domain registrar add GitHub's four A records for the apex and a CNAME for `www` pointing to `<username>.github.io`. Tick "Enforce HTTPS".
4. To edit later: open `companies.csv` on github.com, click the pencil, save. Live in about a minute.

Note: opening `index.html` directly from your computer will not load the List (browsers block reading the CSV from disk). Use GitHub Pages or run `python3 -m http.server` in this folder.
