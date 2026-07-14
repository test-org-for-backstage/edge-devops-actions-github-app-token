## Author Checklist

### Testing
- [ ] Test run link provided (required)
- [ ] Action tested in a workflow successfully

### Documentation
- [ ] README.md updated (if applicable)
- [ ] All inputs/outputs documented

### Versioning
Select the type of release this PR will create upon merging:
- [ ] **MAJOR** version (incompatible API changes / breaking changes)
- [ ] **MINOR** version (new functionality in a backward compatible manner)
- [ ] **PATCH** version (backward compatible bug fixes)

> For more information visit: https://semver.org/

### ⚠️ Version Propagation (Required for ALL version types)

After this PR is merged and a new release is created, the new version **must** be adopted in every repository that calls this action/workflow. Failing to do so may cause callers to silently run outdated or broken versions.

**Steps:**
1. Identify all repositories and workflows that reference this action/workflow (search for `uses: <org>/<this-repo>`)
2. For each caller, open a PR to update the version reference to the new release tag
3. List all version-bump PRs below before this PR can be merged (or get an explicit exemption approved by a reviewer)

**Version bump PRs:**


- [ ] All caller repositories have been identified
- [ ] Version bump PRs are opened (or scheduled) in all caller repositories — links listed in the table above
- [ ] **MAJOR only:** All breaking changes are documented and callers have been notified

## Reviewer Checklist
- [ ] Code reviewed for quality and best practices
- [ ] Documentation is clear and complete
- [ ] Test results verified
- [ ] Version bump is appropriate for changes
- [ ] Version propagation PRs are listed above
