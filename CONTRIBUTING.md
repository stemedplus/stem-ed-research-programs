# Contributing

Thank you for helping prospective students find graduate programs in STEM+ education research.

## What belongs here

Graduate programs and research groups where students can do **education research in a STEM+
field**: science, technology, engineering, mathematics, medicine, or the health professions.
That includes:

* discipline-based education research (DBER) in science, engineering, and mathematics departments
* science, mathematics, and STEM education programs in schools and colleges of education
* medical and health professions education research in medical, nursing, pharmacy, and other
  health professions schools
* history and philosophy of science (including science and technology studies and the history
  of medicine), human dimensions (the social science of people and the environment: human
  dimensions of natural resources, forestry, wildlife, and climate change), and science and health
  communication (including risk and climate communication, public engagement, and science
  journalism). For these three fields, research in the field itself qualifies, not only
  education research.

A program qualifies when named faculty supervise graduate students doing education research
(or, for the three fields above, research in the field).
Programs that train educators without a research component, such as teaching certificates
alone, do not belong here.

Include programs and research groups whether or not they are taking students right now.
Remove a program only when it no longer exists, not when it stops admitting students.

List one program per institution and home department. If one department supports education
research in two disciplines, list both in the same file's `disciplines`.

## Add or update a program

You can do this in any of three ways:

1. **Email** the maintainer (see the README) with the five fields below.
2. **Issue form:** [Add a program](../../issues/new?template=add_program.yml) or
   [Update a program](../../issues/new?template=update_program.yml). A maintainer turns it into a file.
3. **Pull request:** add or edit a file in `programs/` (copy an existing one), then run the checks below.

### The fields

```yaml
id: example-university-chemistry     # same as the file name: institution, then discipline
institution:
  name: Example University
  country: United States
  # ror: https://ror.org/0xxxxxxxx   # optional ROR identifier
home_department: Department of Chemistry   # add partner units after "with"
degree_types: [MS, PhD]                    # BS, MA, MS, MEd, MAT, MHPE, EdD, DA, PhD, Certificate
disciplines: [chemistry]                   # ids from schema/stemedplus_disciplines.json
faculty:
  - name: Firstname Lastname
url: https://example.edu/chem-ed           # optional: program, group, or department page
# closed_to_new_students: true             # optional: shown as "Closed to new students"; remove when it reopens
source: https://example.edu/chem-ed        # where this came from, or "Submitted by <name>, <role>"
last_verified: 2026-11-06                  # when someone last confirmed it
# needs_check: [home_department]           # fields still to confirm with the program
```

### Faculty listings

List faculty only when they agree to be listed, or when the program publicly lists them as
supervising education research students. Do not add email addresses or other contact details.
Anyone can ask to be removed or corrected.

### Checks

```bash
pip install -r requirements.txt
python scripts/build.py --validate  # checks every program file
python scripts/build.py             # also regenerates the README tables
```

You don't need to update the README yourself: after a change reaches `main`, a workflow
regenerates the README tables and commits them. This includes edits made in the browser.

## Handling a request (maintainers)

1. Open the program's file in `programs/` and click the pencil icon to edit it.
2. Change only what the request asks for, and set `last_verified` to today's date.
3. Commit to `main` with a message ending in `Closes #<issue number>`. The issue closes,
   the README updates, and the website republishes on their own.

To add a program, use **Add file → Create new file** in `programs/` and copy an existing file's layout.

## Lists maintained elsewhere

Links to other communities' lists live in `other-lists.yml`. `scripts/build.py` puts them in
the README and on the website, so edit that file, not the README table.

## Keeping the list current

* Each entry's `last_verified` date shows how fresh it is. When you confirm an entry, update the date.
* A scheduled workflow checks every link once a month and lists broken ones in its run summary.
* Entries that cannot be confirmed for two years may be marked `needs_check` or removed.

## Publishing the website

The searchable website in `site/` is built and published by `.github/workflows/pages.yml`.
To turn it on: in the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
The site appears at https://stemedplus.github.io/stem-ed-research-programs/ after the next push to `main`
(or run the workflow by hand from the Actions tab).
