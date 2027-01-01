# PMLR Proceedings Template Repository

This repository serves as a template for preparing the proceedings for PMLR

## Instructions for Proceedings Preparation

### Required Files

To publish your proceedings with PMLR, you need to provide:

1. **A BibTeX file** with details of each paper in the proceedings.
2. **A collection of PDF files** (and optional supplementary files).

### BibTeX File Format

Your BibTeX file must contain:

#### 1. A single `@Proceedings` entry with conference details including:
- `booktitle`: Citation to the volume (e.g., "Proceedings of the Learning for Dynamics and Control Conference")
- `name`: Long name of the conference (e.g., "Learning for Dynamics and Control Conference")
- `shortname`: Conference abbreviation without year (e.g., "L4DC")
- `year`: Conference year (e.g., "2025")
- `editor`: Editors' names in "Lastname, Firstnames" format, separated by "and"
- `volume`: The assigned PMLR number (283)
- `start`: First day of conference in YYYY-MM-DD format
- `end`: Last day of conference in YYYY-MM-DD format
- `address`: Conference location in venue, city, country format
- `conference_url`: URL of the conference website
- `conference_number`: Number in the conference series, if applicable

#### 2. An `@InProceedings` entry for each paper with:
- `title`: Paper title
- `author`: Authors in "Lastname, Firstnames" format, separated by "and"
- `pages`: Page numbers in "startpage–endpage" format
- `abstract`: Paper abstract (can include LaTeX math, HTML tags for emphasis, etc.)

Paper identifiers should follow the format `lastnameYY` where `lastname` is the lowercase last name of the first author and `YY` is the last two digits of the year. For disambiguating papers, use letters (e.g., `reid25a`, `reid25b`).

### Paper and Supplementary Files

PDFs and supplementary files must be placed in the root folder of this GitHub repository, together with the BibTeX file.

- Paper PDFs must have filenames corresponding to their BibTeX entry identifiers (e.g., `reid25a.pdf`)
- Supplementary files must begin with the same ID plus `-supp` suffix (e.g., `reid25a-supp.pdf`)
- Each paper PDF and each supplementary file must be no larger than 20MB. Please tell authors this in your camera-ready instructions; large PDFs can usually be reduced by compressing or downsampling their images. `pmlint` treats larger files as an error from 1 January 2027
- The whole repository must be no larger than 10GB, including its git history. A file stays in the history after it is replaced or deleted, so check file sizes before you commit. With 1,000 papers, the files for each paper must average less than 10MB. If you expect your volume to be larger than 10GB, contact proceedings@mlr.press before adding any files
- For software links, add a `software` field to the BibTeX entry with the URL
- For video links, add a `video` field to the BibTeX entry with the URL

### Permission Forms

One signed permission form is needed for each paper. The author who signs does so on behalf of all the authors. The forms should be:
- Named according to the paper ID with `Permission` suffix (e.g., `reid25aPermission.pdf`)
- Collected in a single zip file called `vXXXpermissions.zip` (e.g., `v283permissions.zip`)
- Uploaded using the private upload link the series editors sent you when your repository was ready (no account needed). If you do not have the link, ask for it at proceedings@mlr.press. Please do not post the link publicly.

**Do not add the signed forms to this repository, your fork or your pull request.** These are public, and the forms contain signatures and contact details.

## Sectioned Proceedings (Optional)

To organize proceedings in sections, add a `sections` field to the `@Proceedings` entry and a `section` field to each paper entry.

## Validate before opening a PR

Before opening a pull request, validate the volume locally with `pmlint`:

```bash
# Install once (from papersite)
bash /path/to/papersite/bin/install-pmlint

# Or run without installing if papersite is a sibling checkout
../papersite/bin/pmlint --check
```

GitHub Actions on this template (and on volume repos `vNNN` / `rNNN`) runs two separate checks as appropriate:

- **`pmlint`** — BibTeX / PDF intake check on every pull request (the initial proceedings submission path). Once a volume is published (`gh-pages` exists), this check skips automatically.
- **`pmlint-posts`** — `_posts` YAML check, only when files under `_posts/` change (post-publication corrections). It does not run on the initial BibTeX/PDF submission.

See [Lint a volume](https://github.com/mlresearch/papersite#lint-a-volume) for details.

## Submission Process

### Initial Proceedings Submission

Once your proceedings are ready:

1. Fork this template repository
2. Add your prepared files according to the specifications above
3. Create a pull request back to the original repository
4. Complete the checklist in the pull request template

The PMLR editorial team will review your submission and publish the proceedings if everything is in order.

## Additional Resources

- [PMLR Specification](https://proceedings.mlr.press/spec.html) - Detailed specification
- [PMLR FAQ](https://proceedings.mlr.press/faq.html) - Frequently asked questions
- [JMLR LaTeX Style Files](https://ctan.org/pkg/jmlr) - Official style files

For questions or clarifications, please contact the PMLR editors at proceedings@mlr.press.
