
git checkout -b chore/disable-version-bump
git commit -S -m "chore: disable incl. of the version bump component"

includes.yaml:
```
- component: '${CI_SERVER_FQDN}/dwp/engineering/pipeline-solutions/gitlab/components/version-control/bump-version@0.3.2'
  inputs:
    source_branch: main
    job_stage: '.post'
    create_changelog: true
  rules:
    - if: '$ENABLE_VERSION_BUMP == "true"'
```
