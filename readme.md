# Security releases of .NET and Node.js are not treated as security updates

Discussion: https://github.com/renovatebot/renovate/discussions/47459

## Current behavior

The `Dockerfile` pins the .NET SDK and Node.js with `customManagers:dockerfileVersions`.
Both upstreams mark security releases with `"security": true` in the release metadata Renovate downloads, but the `dotnet-version` and `node-version` datasources drop the flag.
So there is no way to match these updates in `packageRules`: the `matchJsonata: ["isSecurityRelease"]` rule in `renovate.json` never matches, and security updates wait out the 14 day `minimumReleaseAge` like every other update.

## Expected behavior

Updates which include a release marked `"security": true` get `isSecurityRelease: true`.
The rule in `renovate.json` matches them, so they skip `minimumReleaseAge`, get the `security` label and the `[SECURITY]` commit message suffix.
Other updates still wait 14 days.
