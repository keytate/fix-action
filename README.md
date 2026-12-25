# Keytate Fix, self-hosted

Post-quantum readiness for your repo: find TLS key exchange pinned to classical groups and broken ciphers, inventory the RSA and elliptic-curve use in your code in a CycloneDX 1.6 CBOM, and apply suggested fixes. Everything runs on your machine or your CI runner. No code leaves it.

The same scanner and codemods as the hosted Keytate Fix app. The hosted app opens a pull request only for fixes that passed its measured-confidence gate. The CLI's `fix` command applies codemods without that gate, so review its changes before you commit them.

## 30-second quickstart

**In GitHub Actions.** Add `.github/workflows/keytate-fix.yml`:

```yaml
name: keytate-fix
on: [push, pull_request]
permissions:
  contents: read
  actions: read            # needed by the SARIF upload on private repos
  security-events: write   # findings appear under Security > Code scanning
jobs:
  crypto:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: keytate/fix-action@v0
        with:
          fail-on: broken    # fail the build on cryptography that is broken today
```

You get code-scanning alerts, a `keytate-cbom` artifact with the CBOM, SARIF and findings JSON, and the Broken, Exposed and Quantum counts in the job summary, each finding with its rule's measured accuracy. Private repositories need GitHub Code Security for the alerts; without it the upload is skipped with a warning and everything else still runs.

**On your machine.**

```sh
npx -y github:keytate/fix-action scan
```

This prints findings ranked by risk and writes `keytate-cbom.json`. Node 22 or later, the version the Action itself runs on.

## Readiness report

A customer asks if you are ready for post-quantum encryption. This tests the servers you list, from inside your network, and writes a PDF and a CSV where every answer says what it rests on. It needs Node 24 or later.

Download one file, on a machine that can reach your servers:

```sh
curl -fLO https://github.com/keytate/fix-action/releases/latest/download/keytate-fix.mjs
```

Then:

```sh
node keytate-fix.mjs readiness init                    # writes readiness.json, an example to edit
node keytate-fix.mjs readiness test readiness.json     # tests the servers you listed
node keytate-fix.mjs readiness report readiness.json   # writes readiness-report.pdf and .csv
```

- **It connects only to the servers in your file,** private addresses included. Nothing is sent to Keytate.
- **`test` is free.** `report` needs a key: email hello@keytate.com.
- **`readiness verify` checks the saved results again, offline,** so your customer can too.
- **Every answer is labelled** Tested, Documented, Stated or Unknown. It is evidence, not a certification.
- Test only systems you run or have permission to test.

[See a sample report](https://keytate.com/readiness/sample-report.pdf)

## Action inputs

| Input | Default | What it does |
| --- | --- | --- |
| `path` | `.` | Directory to scan. |
| `fail-on` | empty | Fail the job when a finding is at this tier or worse: `broken`, `exposed` or `quantum`. Empty never fails. |
| `sarif` | `true` | Upload findings to GitHub code scanning. Needs `security-events: write`; private repos also need `actions: read` and GitHub Code Security. If the upload fails the job continues and the SARIF file is still in the artifact. |
| `cbom-artifact` | `keytate-cbom` | Name of the artifact holding the CBOM, the SARIF file and the findings JSON. Empty to skip. |
| `pr` | `false` | Open or update fix pull requests with the workflow's token. Needs `license`. |
| `categories` | empty | Only these fix categories in PR mode, comma separated: `pq-key-exchange`, `weak-cipher`. Empty means both. `pq-kex`, the old name of `pq-key-exchange`, still works. |
| `advisory` | `false` | Also list Advisory findings, which are outside the post-quantum scope (weak hashes, randomness, TLS verification bypasses, JWT, RSA key sizes), in the CBOM, the findings JSON and SARIF (as notes). Informational only: never counted, never fixed, never fails the job. |
| `license` | empty | Keytate Fix license key (`KFX1...`). PR mode only. Store it as a secret. |
| `record` | `false` | Also start the service with docker and record what each port negotiates. See [Measure TLS in CI](#measure-tls-in-ci). |
| `record-base` | empty | Path to a checkout of the base branch, recorded first so the comment shows before and after. |
| `record-timeout` | `120` | Seconds the started service has to answer on its ports. |
| `record-comment` | `true` | On `pull_request` runs, post or update one comment with the results. Needs `pull-requests: write`. |
| `record-artifact` | `keytate-recorder` | Name of the artifact holding the recorder results JSON. Empty to skip. |
| `token` | `${{ github.token }}` | Token for PR mode. The workflow's `GITHUB_TOKEN` is enough with `contents`, `pull-requests` and `issues` write. |

## Action outputs

| Output | What it holds |
| --- | --- |
| `broken`, `exposed`, `quantum` | Finding counts per severity tier. There is no repository grade. |
| `findings` | Number of findings that are not informational. |
| `sarif-file` | Path to the SARIF 2.1.0 file on the runner. |
| `cbom-file` | Path to the CycloneDX 1.6 CBOM on the runner. |

```yaml
- id: keytate
  uses: keytate/fix-action@v0
- run: echo "${{ steps.keytate.outputs.broken }} broken, ${{ steps.keytate.outputs.exposed }} exposed, ${{ steps.keytate.outputs.quantum }} quantum"
```

## Commands

| Command | What it does | License |
| --- | --- | --- |
| `keytate-fix scan [path]` | Ranks findings, writes the CBOM, and optionally SARIF (`--sarif`) and a Markdown summary (`--summary`) | Free |
| `keytate-fix fix [path]` | Applies fixes to your working tree. Each one must parse and clear its finding on a re-scan. Never commits; review with `git diff`. Weak ciphers are never applied: `--report fixes.md` writes them as issues with the checked suggested change | Required |
| `keytate-fix pr` | Opens or updates one pull request per fix category with `GITHUB_TOKEN`. Never merges | Required |
| `keytate-fix report <pci-dss\|cnsa-2> [path]` | PCI DSS 12.3.3 cryptographic inventory or CNSA 2.0 post-quantum readiness report, as CSV and PDF (`--format`, `--out`). Status comes from your Keytate Fix PRs and issues when `GITHUB_TOKEN` and `--repo` are set; `--baseline old-cbom.json` marks what is gone as fixed. An automated inventory, not an audit or certification | Required |
| `keytate-fix readiness` | Tests the servers you list and writes the [readiness report](#readiness-report) | `report` needs one |
| `keytate-fix license [key]` | Shows what a key enables | Free |
| `keytate-fix record [path]` | Starts the service with docker, handshakes each published port on localhost and writes `keytate-recorder.json` (`--out`, `--base`, `--baseline`, `--comment`, `--timeout`, `--build-timeout`) | Free |

`--fail-on broken|exposed|quantum` gates CI. Exit codes: `0` ok, `1` a finding at or above `--fail-on`, `2` error, `3` license missing or invalid.

## Fix pull requests from your own CI

```yaml
permissions:
  contents: write
  pull-requests: write
  issues: write
  actions: read
  security-events: write
steps:
  - uses: actions/checkout@v4
  - uses: keytate/fix-action@v0
    with:
      pr: true
      license: ${{ secrets.KEYTATE_FIX_LICENSE }}
```

PR mode uses the workflow's own token, on the default branch. Each format-changing PR opens with a Data migration section explaining how existing ciphertexts, signatures and keys keep working.

## Measure TLS in CI

The scan reads your code. The recorder checks the running service. It starts your service from `compose.yaml` (or `docker-compose.yml`), or from a `Dockerfile` with `EXPOSE` ports. Then it connects to each published port on localhost the way a current browser does, offering `X25519MLKEM768`, and records what the port negotiates. It also reads `node -v`, `go version` and `openssl version` in each container.

```yaml
name: keytate-record
on: pull_request
permissions:
  contents: read
  pull-requests: write     # for the one recorder comment
jobs:
  record:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/checkout@v4      # optional: the base branch, for before and after
        with:
          ref: ${{ github.base_ref }}
          path: .keytate-base
      - uses: keytate/fix-action@v0
        with:
          sarif: false
          record: true
          record-base: .keytate-base
```

The job summary and the pull request comment read like this:

```text
api:8443 negotiates X25519MLKEM768 (post-quantum).
web:443 negotiates X25519 only (not post-quantum).
Node v18.19.0 in web is too old for ML-KEM; Node 24.5+ (or 22.20+) is needed.
web:443. Before: X25519 only. After: X25519MLKEM768.
```

The `keytate-recorder` artifact holds `keytate-recorder.json` (`schemaVersion` 1). For each port it lists the service, the TLS version, the key exchange group, the cipher and whether the group is post-quantum. For each container it lists the runtime versions it found.

- The comment is one comment, updated on each run. A pull request from a fork gets a read-only token, so there the results go to the job summary only.
- The recorder dials only localhost. Its other call is the GitHub API, for the comment. Build logs, the environment and the resolved compose config are never printed.
- It does not run on `pull_request_target`, which would start a pull request's code with a write token.
- Containers, networks and the built image are always removed, also when the job is cancelled.
- With no compose file or `Dockerfile` it skips with a one-line note. Ports a compose service does not publish are not checked.

## License keys

Scanning, the CBOM and `readiness test` are free. `fix`, `pr`, `report` and `readiness report` need a key. Keys are checked offline against a public key built into the CLI: there is no network call and no phone-home.

Self-hosted is licensed per organization: one key per GitHub organization (or user account), covering every repository that owner has, for one year. To get a key, email hello@keytate.com.

A key is one line, `KFX1.<payload>.<signature>`:

- `payload` is base64url JSON: `{"v":1,"id":"lic_…","sub":"Acme Inc","owners":["acme"],"features":["fix","pr","report"],"iat":"2026-12-04","exp":"2027-12-04"}`
  - `owners`: the GitHub organization (or user) the key is licensed to. It works on any repository that owner has, and on no other. A customer key names one owner.
  - `features`: what it enables. Keys issued before compliance reports existed list `["fix","pr"]`; `fix` also enables `report`.
  - `exp`: the last valid day, in UTC.
- `signature` is the base64url Ed25519 signature of `KFX1.<payload>`.

Pass the key as `KEYTATE_FIX_LICENSE` or `--license`. In Actions, store it as a secret.

## Privacy

- `scan` and `fix` make no network calls.
- `pr` talks only to the GitHub API, with your token.
- `readiness test` connects only to the servers you list, and `readiness report` and `verify` make no network calls.
- `record` dials only localhost, plus the GitHub API for its pull request comment.
- The SARIF upload and the CBOM artifact stay in your GitHub account.

## License

Scanning, the CBOM and `readiness test` are free for any use. `fix`, `pr` and the reports need a license key. Full terms in [LICENSE](LICENSE).
