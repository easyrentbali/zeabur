# ERB integration of Zeabur v0.3.11

The published `erb-dashboard-install` branch merges official release
`v0.3.11`, commit `320ec319d0f263b03399171565c2dccd0e9c5ee1`, without
rewriting the existing ERB commit history.

The previous installer was implemented before upstream offered dashboard
installation. Upstream now supplies administrator checks, server plans,
dependency stages, non-forced server-side apply, conflict review and retained
namespace/CRD handling through Zeabur Catalog's engine. This integration uses
that implementation and removes the superseded ERB installer and embedded
manifest bundle. Existing installations are discovered, not installed or
upgraded merely by updating the dashboard.

ERB behavior retained alongside the new upstream model:

- Service titles read the validated `zeabur.com/display-name` annotation;
  Kubernetes names, references, route parameters and mutation targets keep
  their original identities.
- Node titles read `erb.easyrentbali.com/display-name`; identity and server
  health decisions remain separate.
- Other namespaces remain collapsed by default, with upstream's permission
  filtering and adoption controls.
- Installed component images expose application versions and immutable image
  references separately from Helm chart versions.
- Legacy VictoriaLogs detection requires its exact known namespace, name,
  labels and image family.

The manually dispatched `erb-upstream-verify.yml` workflow first generates API
files with the pinned Nix/Rust environment and runs backend and frontend
regressions. Its publication phase requires those generated files to be
committed, builds only the dashboard image, and signs its digest and source
receipt. Neither phase changes the cluster or builds customer applications.

The fork publishes `ghcr.io/easyrentbali/zeabur-oss-fork`. The older
`zeabur-oss` package rejects this repository's workflow token, so this package
keeps publication under the fork's own permissions. No credentials or grants
are changed. A reviewed push whose message includes `[publish-image]` selects
the publication phase; other source pushes only verify and generate schemas.

The existing PR52 operational tracker owns deployment qualification, recovery
evidence, Identity and infrastructure preservation, exact runtime image
readback and authenticated hosted acceptance. Source integration and local
checks alone do not establish deployment or passkey acceptance.
