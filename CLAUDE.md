# predictions

Matthew's public ledger of dated predictions, mostly about agents and office
work. Prose only, no code, no build. The point of the repo is the dates, so
he can point back at an entry later.

## Layout

* `README.md` - Matthew's own intro (his words, leave them as they are),
  then the table of predictions (date, title link, status).
* `predictions/YYYY-MM-DD-short-title.md` - one prediction per file.
  Matthew also edits these on github.com; pull before editing and keep his
  wording.

## Adding a prediction

1. New file in `predictions/` named with the date he said it.
2. Sections, in order: `The prediction`, `What it probably looks like`,
   `Why I think this` when he gave a reason, then anything specific to that
   one (parts a company would need, a diagram). Mermaid diagrams render on
   GitHub. Link related predictions at the bottom.
3. Add a row to the README table, newest at the bottom.
4. Commit and push the same day, one commit per prediction.

## Checking a prediction later

The original text stays as written. Add a dated section at the bottom of the
file (`## 2027-06-01 check`) saying what happened, and change the status in
the file and in the README table to `right`, `wrong`, or `partly`.

## Wayback Machine

`.github/workflows/wayback.yml` runs on every push to `main` and saves the
repo page, the commit page, and the raw text of each changed `.md` file (at
that commit) to the Wayback Machine. A manual run from the Actions tab saves
every `.md` file. A failed save turns the run red; re-run it from the Actions
tab. Snapshots are listed at
`https://web.archive.org/web/*/github.com/Floral-Overcast/predictions*`.

## History

The commit history is the record. Add commits on top; leave the existing
ones as they are (no amend, rebase, squash, or force push).

## Wording

* The predictions are Matthew's. Write up what he said and keep close to his
  wording; ideas Claude adds get proposed to him in chat first.
* General concepts only. Code, scripts, configs, and the details of how his
  own tools do it stay in their own repos.
* First person singular, plain and hedged ("I think", "probably"). Say what
  the prediction is and stop. Hyphens, never em dashes.
* Offices and companies in general, with no named companies or people.
