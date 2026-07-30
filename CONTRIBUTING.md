# Contributing

Thanks for looking. These are the defaults for every repository in this
organization; a repo with its own `CONTRIBUTING.md` overrides this one.

## Before you write code

**Open an issue first** for anything beyond an obvious fix. Most of these repos
are parts of one system, and a change that is locally correct can be wrong at
the seam. An issue costs you five minutes and can save a rewrite.

Obvious fixes — a typo, a broken link, a crash with a one-line cause — go
straight to a pull request.

## Making a change

1. **Branch from the default branch.** Never commit to it directly.
2. **Run the tests before you push.** Every repo's README says how under *how do
   I verify it*. "CI will tell me" is not a substitute: it is slower for you and
   noisier for everyone.
3. **Keep the change to one purpose.** A PR that fixes a bug and reformats a
   file is two PRs, and the reformatting will hide the fix in review.
4. **Say what you did and why.** The diff shows what changed; the description
   has to explain what you were trying to achieve and what you considered.

## What review looks for

- Does it do what it says, and is there a test that would fail without it?
- Does it fail loudly when it fails? Silent degradation is treated as a defect
  here, not as robustness.
- Does it leave less to maintain, or more?

## Automated contributions

If a change was produced with AI assistance, say so in the PR — there is a
field in the template. It is not a mark against the change; it tells a reviewer
where to look harder.

## Licensing

By contributing you agree your contribution is licensed under the repository's
own licence. Repos differ — check the `LICENSE` file in the one you are
touching.
