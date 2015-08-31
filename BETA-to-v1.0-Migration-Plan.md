# BETA => v1.0 Migration Plan

- [x] Branch `master` into `__BETA__`

- [x] Add deprecation warnings to `__BETA__` ***only***

- [ ] Lock down `__BETA__` and deploy it as-is until shutdown
  - [ ] `__BETA__` should be deployed against the existing ES cluster and we will hold off on schema changes that are not backwards compatible, until the deprecated service has been shut down
  - [ ] All non-sem-ver (`pelias.mapzen.com/search` vs `pelias.mapzen.com/v1.0/search`) requests will be proxied to the `__BETA__` service via the new `v1.0` service

- [ ] Implement v1.0 features/updates
  - [ ] Create feature branches per issue
  - [ ] Test on `bigdev`, as before
  - [ ] Merge into `master` and then `production`
  - [ ] Build production on `prodbuild` and run acceptance tests
  - [ ] If tests pass, roll build to `prod`

- [ ] Deploy `v1.0` service off of `production` branches and treat as current production environment going forward