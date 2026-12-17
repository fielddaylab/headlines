# Field Day GitHub-CI Action Workflows

`main.yml` is the only workflow in this repository.

## Unity WebGL Build `main.yml`

Builds the WebGL player and publishes it to the Vault staging CDN. Three jobs, all of them
calls into the shared `VaultLearningGames/vault-publisher` workflows:

* `build` — `unity-build.yml@v1`. Skipped on `delete` events. Outputs the build as an artifact.
* `preview` — `publish-preview.yml@v1`, `needs: build`. Uploads that artifact with `game: headlines`.
* `remove-preview` — `publish-preview.yml@v1`, runs only when `github.event_name == 'delete'`,
  so deleting a branch removes its preview from the CDN.

Triggers: `push`, `delete`, `workflow_dispatch`. There is no branch filter — every branch that is
pushed gets its own build and its own preview.

A build lands at:

    https://builds.vaultlearninggames.org/fieldday/headlines/<branch>/

The slug is the `game:` input in `main.yml`.

Secrets, all three passed explicitly because `secrets: inherit` does not cross GitHub orgs and
`vault-publisher` lives in another org:

* `UNITY_EMAIL`
* `UNITY_PASSWORD`
* `UNITY_SERIAL`

The Unity version is not set here. `unity-build.yml` reads it from
`ProjectSettings/ProjectVersion.txt`, so bumping the editor in the project is enough.

Publishing to production on Vault is a human action, taken in Vault. Nothing in this repository
deploys to production.

The repository still carries a `DEPLOY_DIR` secret, and the organization still carries the
`FIELDDAY_*` deploy and VPN secrets, from the retired `fielddaylab.wisc.edu` rsync deploy.
Nothing on this branch reads them; they remain because other branches still do. Do not configure
them for a new project.
