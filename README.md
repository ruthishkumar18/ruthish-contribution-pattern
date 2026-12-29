# RUTHISH GitHub contribution pattern

This public repository contains a scheduled workflow that maps a 5×7 pixel font spelling **RUTHISH** onto selected dates of the GitHub contribution calendar.

## Schedule

- Start date: **2026-11-01**
- Automated check: **every 3 hours**
- Date selection: **Asia/Kolkata**
- Last planned pixel date: **2027-08-14**
- Planned active pixels: **108**
- Pixel date mapping: [pixel_dates.csv](pixel_dates.csv)
- Date calculator: [scripts/draw_contributions.py](scripts/draw_contributions.py)
- Workflow: [.github/workflows/ruthish-contributions.yml](.github/workflows/ruthish-contributions.yml)

## How it works

The scheduled GitHub Actions workflow checks the current date in Asia/Kolkata several times during the day. On a selected active date, it appends one dated record to `contribution-log.md` and commits that change using the GitHub noreply email associated with this account. The first successful run on that date records the pixel. Repeated runs do not create duplicate commits. On other dates, it exits without committing.

**Keep this GitHub account dedicated to the pattern during the design period.** Do your regular coding, repository updates, and other commits on your separate work account. Do not manually push commits to this pattern account or repository on empty dates, because any other eligible contribution on those dates can create unwanted green squares. The automation itself does not create a commit on an empty pattern date.

The manual `workflow_dispatch` option defaults to **dry run**, so it previews the result without committing. To manually make a commit on an active date, select the workflow's **Run workflow** option and set `dry_run` to false.

## Notes and limitations

- The verified design is a 5×7 pixel font spelling **RUTHISH**, with one blank week between letters: 108 active pixels across 41 calendar-week columns.
- This project creates automated, dated repository activity to form a visual pattern. It should not be represented as substantive day-to-day software development.
- GitHub decides whether a commit qualifies for the contribution graph and the shade of green shown. The pattern aims for visible green squares, but the exact shade and intensity cannot be forced.
- The automation is designed to leave every planned empty date without a commit from this repository. This cannot prevent green squares caused by other eligible activity on the same account, so keep this account dedicated and avoid other contributions during the pattern period.
- Contribution attribution may depend on the commit email being associated with your account, repository default-branch status, and GitHub profile settings.
- GitHub Actions can still delay or skip scheduled runs. Checking every three hours reduces the chance of missing an active date, but cannot guarantee every run.
- Past missed dates are not backdated. The pattern will continue with genuine commits on the actual active dates going forward.
- To display anonymized private contribution activity, use the private contribution display setting on your profile. This repository is public, so its contents and workflow are visible to everyone.

## Test the date calculator locally

Run these commands with Python 3.10 or later:

```bash
python scripts/draw_contributions.py --date 2026-11-01 --dry-run
python scripts/draw_contributions.py --date 2026-11-09 --dry-run
```

The first date is an active pixel date. November 9, 2026 is not an active pixel date.
