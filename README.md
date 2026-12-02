# Test 2026-12-02: pull_request_target policy

## Question

From 2026-12-02, GitHub blocks `pull_request_target` by default on public repositories that have no applicable
Actions event policy. Is this repository blocked, although it was created on 2026-10-30, after Actions policies
went GA on 2026-09-17? Does a repository policy that allows the event for one workflow file lift the block for
that file only?

## Setup

Two workflows on `main` (GitHub reads `pull_request_target` workflows from the default branch only). They run
only for pull requests into this branch:

- `.github/workflows/pull-request-target-policy-default.yml`: no policy targets it, so only the default rule decides.
- `.github/workflows/pull-request-target-policy-allowed.yml`: the repository policy
  `allow-pull-request-target-2026-12-02` (id 19364, active) targets this file only and allows
  `pull_request_target`, `pull_request`, `push` and `workflow_dispatch`.

Both jobs check out the pull request head into `pr/` and read only `pr/case.txt`. No step runs code from the pull
request and no secret is read.

On 2026-12-02, `GET repos/{owner}/{repo}/actions/policies` lists only policy 19364. The default rule isn't listed.

## How to run

Open a pull request from `test/2026-12-02-pull-request-target-policy-pr` into this branch, or push to that head branch.

## Expected

- `pull-request-target-policy-allowed.yml` runs and checks out the head commit.
- `pull-request-target-policy-default.yml` fails before any job runs, with an error annotation like
  "Event 'pull_request_target' is not allowed to trigger Actions workflows". If it runs instead, this repository
  isn't covered by the default rule, because it was created after GA.

## Result

Not run yet.

## Conclusion

Not run yet.
