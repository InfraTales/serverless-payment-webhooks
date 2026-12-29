# Local test report

Local run on 2026-12-29 against commit `4969793` (Merge pull request #4
from InfraTales/docs/cost-10k-secret), with the wording/backlink edits in
this change applied. No AWS credentials were used and nothing was deployed.

Environment: Node.js v24.22.1, npm 10.9.4, Linux.

## Commands and results

| Command | Result |
|---|---|
| `npm ci` | Passed — 436 packages installed (one deprecation warning for `glob@10.5.0`). |
| `npm test` (first attempt, default Jest workers) | Did not complete: Jest workers were killed by the OS for memory (SIGKILL) on this shared machine. 2 suites passed, 31 tests passed, 6 suites failed to run, exit 1. No test assertions failed. |
| `npm test -- --maxWorkers=2` | 7 of 8 suites passed, 63 tests passed; the remaining suite (`test/infra/stack.test.ts`) was again memory-killed. Run on its own (`npx jest --runInBand test/infra/stack.test.ts`) it passed: 12 tests. |
| `npm run check` (with `taskset -c 0` and `NODE_OPTIONS=--max-old-space-size=3072` to fit this machine's memory) | **Passed, exit 0.** Typecheck (`tsc --noEmit`), lint (`eslint .`), tests, and `cdk synth` (with cdk-nag) all passed. Tests: **8 suites passed, 75 tests passed**, 0 snapshots. |
| `npm run test:int` (DynamoDB Local integration suite) | Not run locally: Docker is not available on this machine and no DynamoDB Local was listening on port 8000. CI runs this suite against DynamoDB Local 3.3.2 on every push to `main` and every pull request (the `dynamodb` job in `.github/workflows/ci.yml`). |

## Notes

- The memory kills above are a property of this shared local machine
  (about 8 GB total, heavily loaded during the run), not test failures:
  every suite passed when run within the available memory, and the full
  `npm run check` passed end to end.
- This change is documentation/metadata only (README, `package.json`
  description, a CI workflow comment, and this report). No code or
  behaviour was changed.
