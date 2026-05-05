This is a draft and needs organization. Just acting as a place to store things ATM (2025-11-04)


Copy and Paste this checklist into an Issue

```markdown
- [ ] `devtools::document()`
- [ ] `devtools::check()`
- [ ] `devtools::install()`
- [ ] `use_this::use_version("minor", push = FALSE)`
- [ ] `usethis::use_package("ggplot2", "Suggests")` adds packages to DESCRIPTION Imports in alphabetical order.
```

# just notes right now
- tag exact AWS deployment commit (regardless of branch) on `artis-model` and `artis-hpc`
- Update `CHANGELOG.md` 
- Update `renv.lock` file OR explict record of dependencies. 
- Update `README`
  - bump version number in citations
  - Update "what's new" section
- Update `./inst/CITATION` file - bump version (Probably need to move this to root)
- Pull Request `develop` or release staging branch to `main`
- If solo maintainer/developer - Click "Merge without waiting for requirements to be met (bypass rules)"
- Check dropdown in "Bypass rules and merge" button - ensure "create a merge commit" 
- outside collaborations are required to go through code review before changes are integrated. 
- Add more detail to merge commit title like "Merge Release 1.2.0 (#185) Improve fishmeal preference"
- Click "confirm bypass rules and merge"

- Draft a new release on `main`
  - use existing outline template to fill in release information
- Announce on `Seafood-Globalization-Lab` Discussions page

