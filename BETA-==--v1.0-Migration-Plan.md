# BETA => v1.0 Migration Plan

1. Branch `master` into `__BETA__`

2. Add deprecation warnings to `__BETA__` ***only***

3. Lock down `__BETA__` and deploy it as-is until shutdown
  1. `__BETA__` should be deployed against the existing ES cluster and we will hold off on schema changes that are not backwards compatible, until the deprecated service has been shut down
  2. All non-sem-ver (`pelias.mapzen.com/search` vs `pelias.mapzen.com/v1.0/search`) requests will be proxied to the `__BETA__` service via the new `v1.0` service

4. Implement v1.0 features/updates
  1. Create feature branches per issue
  2. Test on `bigdev`, as before
  3. Merge into `master` and then `production`
  4. Build production on `prodbuild` and run acceptance tests
  5. If tests pass, roll build to `prod`

5. Deploy `v1.0` service off of `production` branches and treat as current production environment going forward