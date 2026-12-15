# sch_list.: Malaysian Schools Directory

A website that lists every school in Malaysia (10,230 schools) and lets you browse them by state, type, level, PPD and town.

## Live site

https://sekolah.suresh.app, hosted on Vercel. Every push to `main` deploys automatically. `vercel.json` serves the folder as a plain static site (no build step) and sets cache and security headers.

## Put it online with GitHub Pages instead

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the branch and the `/ (root)` folder, and save.
4. After a minute the site is live at `https://jomkumpul.github.io/sch_list./` (GitHub shows the exact address on the Pages settings page).

Any static web host works the same way: upload `index.html` and the `data` folder. Opening `index.html` straight from your computer does not work, because the page fetches its data over the web.

## What the site does

- **Browse by category:** State, Type, Level, PPD and Town, each with school counts that follow your other filters.
- **Search** by name, code, town, postcode, email or phone. Press `/` to jump to the search box.
- **Table:** sortable columns, paging and a totals row (schools, pupils, teachers) for the current filter.
- **Summary view:** schools, primary and secondary counts, pupils, teachers and pupils per teacher for each value of the chosen category.
- **Detail panel** for each school, with clickable email, phone and map link.
- **Export CSV** of whatever is filtered.
- **Shareable views:** filters and search are kept in the address, so a link opens the same view.
- **Loading, offline and error states:** a skeleton while loading, an offline message that loads by itself when the connection returns, and a Try again button if the server fails.

## Editing

Every school's detail panel has **Edit school** and **Delete school**, and **Add school** is in the top bar. Edits are saved in the visitor's own browser only; other visitors don't see them.

To publish edits for everyone, open **Changes → Save data file** and commit the downloaded `schools.data.json` to `data/` in place of the old one.

## Data

| File | Contents |
| --- | --- |
| `data/schools.data.json` | The data the site loads (fields + rows) |
| `data/schools.csv` | The full list for Excel (UTF-8) |

Fields: code, name, type, level, state, PPD, town, address, postcode, phone, email, pupils, teachers, latitude, longitude.

Source: the public school directory at [ekoko.my/sekolah](https://ekoko.my/sekolah), which republishes Ministry of Education (KPM) data. Postcodes and phone numbers had lost their leading zeros there, and these are restored. "TIADA" means "none". 15 schools have no coordinates and 11 have no pupil count in the source.

## Refresh the data

```sh
python3 scripts/scrape.py out        # downloads every school page (about 30 minutes); resumes if stopped
python3 scripts/build.py out data    # writes the data files
rm data/schools.js data/schools.json # only the offline version uses these
```

The state listings on the source site are sorted by name. When two schools in a state share a name, one can be skipped at a page boundary. `scrape.py` prints a warning when a state comes up short, and the missing school can be found in the per-type listings at `/sekolah/jenis/…`.
