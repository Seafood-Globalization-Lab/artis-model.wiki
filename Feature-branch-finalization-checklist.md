Use this checklist before merging a pull request from a feature branch into `develop`.
Adapted from the standard `usethis::use_release_issue()` release-prep workflow (as used for Posit/tidyverse package releases, e.g. Julia Silge's [Butcher package](https://github.com/tidymodels/butcher/issues/299) release checklist).

## Prepare for merge into `develop`

### Initiate Pull Request

- [ ] **Open a draft pull request on GitHub** This will be the "construction site" for the integration.

### Finish up Software Dev tasks

- [ ] **Update docs** — run `devtools::document()` to regenerate roxygen docs/man pages
- [ ] **Sync DESCRIPTION with roxygen headers** — confirm every package referenced via `@importFrom`/`@import` in function roxygen headers is declared in `DESCRIPTION` (`Imports`/`Depends`), and that nothing listed in `DESCRIPTION` has gone unused; `devtools::check()` will flag most mismatches, or use `attachment::att_amend_desc()` to auto-sync
- [ ] **Run test suite** — `devtools::test()` (or `testthat::test_dir()`) passes with no failures/warnings
- [ ] **Document testing notes in the PR**; explain what was tested and any known caveats
- [ ] **Full check** — `devtools::check()` passes with 0 errors/warnings
- [ ] **Build package** — confirm it builds cleanly (`devtools::build()` or equivalent)

### Update Documentation

- [ ] **Update `CHANGELOG`** — add an entry under the current unreleased/dev section describing the new scripts/feature; reference the relevant commit hash(es) (short SHA, e.g. `a1b2c3d`) and/or PR/issue number so each entry is traceable back to the exact change. 
> [!TIP]
>Use GenAI skill `draft-changelog-entry` in `lab-genAI-toolbox` to complete this task. 
- [ ] **Update README** (if releasing onto `develop`)

### Prep for PR merge into `develop`

- [ ] **Sync branch** — `git pull` / rebase against `develop`, resolve any conflicts locally FIXIT (insert git workflow specifics)
- [ ] **Push branch** — `git push`
- [ ] **Notify the team** — short PR summary or Slack note so reviewers know what's landing (internal equivalent of drafting a release blog post)
