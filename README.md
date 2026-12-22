# easir/workflows

Reusable GitHub Actions workflows shared across the easir organisation. 43 repositories
call `cicd.yaml`, so treat every change here as a change to everyone's CI.

## Workflows

| workflow | what it does |
|---|---|
| `cicd.yaml` | the main pipeline: install, lint, static analysis, tests, image build, manifest, deploy |
| `cicd-dev.yaml` | same, for development branches |
| `deploy-app.yaml` | deploy an already built image |
| `bugfix-app.yaml` | bugfix branch pipeline |
| `composer-audit.yaml` | scheduled `composer audit --locked`, reads composer.lock, never installs |
| `cicd-cleanup-cache.yaml` | drops caches for a closed branch |

Always reference `@master`. A few callers still pin feature branches; that is drift, not a pattern.

## Calling cicd.yaml

```yaml
jobs:
  cicd:
    uses: easir/workflows/.github/workflows/cicd.yaml@master
    with:
      PhpVersion: "8.4"
      EnablePhpstan: true
    secrets:
      token: ${{ secrets.GITHUB_TOKEN }}
      numa-numa-token: ${{ secrets.GH_TOKEN }}
      docker-reg: ${{ secrets.DOCKER_REGISTRY_URL }}
      docker-login: ${{ secrets.DOCKER_LOGIN }}
      docker-pass: ${{ secrets.DOCKER_REGISTRY_PASSWORD }}
      chartmuseum-url: ${{ secrets.CHART_REPOSITORY_URL }}
      gh-ssh-key: ${{ secrets.GH_SSH_KEY }}
      defectdojo-token: ${{ secrets.DEFECTDOJO_SANDBOX_TOKEN }}
```

`numa-numa-token` needs cross repository read, it is what lets composer and the submodule
checkout reach private easir repositories.

## Input naming

- `Enable*` is off by default, you opt in
- `Disable*` and `Skip*` are on by default, you opt out

Keep new inputs on that convention.

## Inputs you will actually use

### PHP

| input | default | notes |
|---|---|---|
| `PhpVersion` | `8.1` | minor only, no bugfix version. Also passed to `docker build` as build arg `PHP_VERSION` (a Dockerfile can use it with `ARG PHP_VERSION`) |
| `PhpExtensions` | `pdo_sqlite` | comma separated |
| `PhpcsWorkdir` | `./src/` | where the code lives |
| `SkipPhpcs` | `false` | |
| `EnablePhpstan` | `false` | runs `composer exec -- phpstan analyse` |
| `EnablePsalm` | `false` | being retired across the estate, do not add it to new repositories |
| `LintContainer` | `""` | comma separated environments for `bin/console lint:container`, needs `bin/console` |
| `ComposerAudit` | `""` | `report`, or the lowest severity that should fail the build |
| `ComposerVersion` | `latest` | |
| `ComposerAdditionalArguments` | `""` | `--no-scripts` here means composer scripts must run somewhere else |

### Tests

| input | default | notes |
|---|---|---|
| `SkipTests` | `false` | skips the whole test job |
| `SkipUnitTests` | unset | skips phpunit only |
| `UseMakeTargets` | `""` | runs `make <targets>` before the test steps |
| `RunBehatTests` | `false` | |
| `BehatUsePostgresql` | `false` | |

### Services for tests

MariaDB and Redis start by default. PostgreSQL is opt in.

| input | default | notes |
|---|---|---|
| `DisableMariadb` | `false` | MariaDB 10.6.10, root/root on 127.0.0.1:3306, one database `zebra-tests` |
| `DisableRedis` | `false` | valkey 8.1.5 on 6379 |
| `EnablePostgres` | `false` | exports `DATABASE_URL` for you |
| `PostgresVersion` | `16` | |
| `PostgresSchema` | `app` | created after the container is up, also put in `DATABASE_URL` |

Anything the test database needs beyond that - extra databases, extra schemas, fixtures -
belongs in the application's own test bootstrap, not here. A bootstrap runs the same way
locally and in CI, it can do things SQL cannot (migrations, seeding), and it needs no input
on this workflow. `sad-dsm` does it that way.

Do not reach for a docker `/docker-entrypoint-initdb.d` mount instead. Those scripts are
written against the local compose topology, with its own roles and users, and in CI they
fail on the first missing role - which kills the container, because postgres aborts
initialisation when a script errors.

### Image, manifest, deploy

`SkipImageBuild` (default `true`, ignored when the PR carries the `deploy-test` label),
`UseManifest`, `Platforms`, `WithTarget`, `RunSBOM`, and the `Sentry*` group.

### Node

`UseNPM`, `NodeVersion`, `DisableNodeBuild`, `DisableKarmaTests`, `DisableJestTests`,
`AdditionalJestParameters`.

## What every SAD service runs

Applies to `ce-sad` and the `sad-*` PHP services that call `cicd.yaml`. The frontends
(`sad-frontend`, `ce-sad-frontend`) are not covered here.

| step | what the caller sets |
|---|---|
| install | `PhpVersion: "8.4"` |
| tests | nothing: phpunit runs by default, never set `SkipTests` or `SkipUnitTests` to `true` |
| static analysis | `EnablePhpstan: true` |
| coding standard | nothing: phpcs runs by default, never set `SkipPhpcs` to `true` |
| composer audit | `ComposerAudit: "high"`, plus a weekly `audit.yaml` calling `composer-audit.yaml` |
| container lint | `LintContainer: "*"` |
| image build | nothing: `master` always builds, a PR builds when it changes the `Dockerfile` or carries `deploy-test` |

`SkipImageBuild: ${{ github.ref != 'refs/heads/master' }}` does what the default already does.
Only a repository whose default branch is not `master` needs it, keyed on its own branch
(`sad-nvap` uses `main`).

### Repositories that differ

State on 2026-12-21. A service that cannot run a step gets a row here, with the reason, in the
same PR that changes its caller.

| repo | differs in | why |
|---|---|---|
| `ce-sad`, `sad-pks` | `SkipUnitTests: true`, `UseMakeTargets: local-tests` | tests need the `cengine`, `skoda_lms` and `zebra` databases and extra env vars; `make local-tests` sets them up, migrates, seeds, then runs phpunit |
| `ce-sad`, `sad-pks` | no `LintContainer` | Laravel, no `bin/console` |
| `ce-sad`, `sad-pks` | no `ComposerAudit` | open high advisories: `phpseclib/phpseclib` 4.0.4 (both), `mtdowling/jmespath.php` 2.9.2 (`sad-pks`) |
| `sad-aftersales` | `LintContainer: "prod,test"` | the dev container does not build: `messenger.yaml` routes to `async`, which is defined only for prod and test |
| `sad-leads` | `LintContainer: "dev,staging,test"` | the prod container failed `lint:container` when the gate was added, cause not found yet |

`sad-data-pool`, `sad-dsm`, `sad-idk`, `sad-nadin`, `sad-nvap`, `sad-pao`, `sad-pvs-light` and
`sad-sso` match the table above.

## Traps

- **`EnableMysql` and `EnableRedis` do nothing.** They are declared but never read. At
  least one repository sets them anyway, so removing them would break that caller:
  an unknown input to `workflow_call` is a hard error, not a warning. Leave them.
- **Redis starts without a readiness check.** MariaDB and PostgreSQL wait for the server to
  answer before the job moves on, Redis does not.
- **Two steps are hardcoded to one application**, both `if: app == 'zebra'`: the `migrate`
  step and the elasticsearch one. New per application behaviour belongs in an input, or in
  the application's own test bootstrap, not in another `if`.
- **Static analysis is not gated on tests.** `EnablePhpstan` is the only switch for phpstan.
  It used to also require `SkipUnitTests != true`, which meant a repository running its tests
  from a Makefile could never have static analysis.
