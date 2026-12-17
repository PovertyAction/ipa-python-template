# Contributing and Reviewing Pull Requests

This guide covers how to open a pull request (PR) in this repository, which PR template
to use, what human and AI reviewers check, and how reviewers report test results. It
applies to the template repository and to every project created from it.

Two companion files, written for both people and AI agents:

- [PR_GUIDELINES.md](PR_GUIDELINES.md): how to write the PR description, section by
  section.
- [PR_FOLLOWUP_TEMPLATE.md](PR_FOLLOWUP_TEMPLATE.md): the report a reviewer posts after
  testing a PR.

## Branches

Follow the branch naming scheme the repository already uses (check with
`git branch -r`). If it has none, use the prefixes on the IPA Knowledge Hub
[Contributing page](https://data.poverty-action.org/CONTRIBUTING.html). Do not push
directly to `main`; open a PR.

## Choose a PR Template

  | Template                         | Use for                                                                      | How to load it                      |
  | :------------------------------- | :--------------------------------------------------------------------------- | :---------------------------------- |
  | Code fix / maintenance (default) | All PRs for now: bug fixes, refactors, tooling, dependencies, documentation | Loads automatically on every new PR |

Templates for other kinds of work (for example, automation scripts or data access) may
follow. When they exist, they will live in `.github/PULL_REQUEST_TEMPLATE/` and load
with `?template=<file>.md` at the end of the PR URL, or with
`gh pr create --template <file>.md`.

## Fill In the Template

[PR_GUIDELINES.md](PR_GUIDELINES.md) explains who each section is for and how to write
it, including rules for AI agents that draft PRs. In short: write Summary, Why, and How
to Test in plain language; give numbered test steps, each with what the reviewer should
see; put technical detail in Implementation Notes; and tick only the checks that were
actually done. Text inside `<!-- -->` markers is guidance; it stays hidden in the posted
PR, so there is no need to delete it.

Never paste survey data, respondent names, IDs, phone numbers, GPS coordinates, or other
personal information into a PR, its comments, or screenshots. Describe the data instead
(for example, "baseline survey, 1,204 households").

Datasets, logs, and outputs should be gitignored, so reviewers cannot see them in the
diff. Describe the ones a PR creates or changes in Behavior Change: which file, which
script produced it, and what changed.

## Before Requesting Review

Run these from the project root and report them in the "Author ran" line of "How to
Test":

```bash
just lint-py                        # Lint Python code with ruff
just fmt-python                     # Format Python code with ruff
uv run pre-commit run --all-files   # All git hooks: ruff, markdown, spelling, notebooks (also run in CI)
```

Also run the code the PR changes (its script, notebook, or tests, if the project has
them) and report the result. If it stops with a traceback, report the exception type and
message and the `file:line` where it stopped.

## Review a PR

Reviews have two parts. They check different things, and neither replaces the other.

  | Reviewer                                                              | Focus                                                                                                                                                                                                     |
  | :-------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | Human (a team member or a GRDS member listed in `.github/CODEOWNERS`) | Research logic, data decisions, and outputs: are the cleaning decisions and specifications right for the research question, are changes in N explained, and do the key takeaways follow from the numbers? |
  | AI (Claude Code, GitHub Copilot, or another AI reviewer)              | Consistency, style, and mechanical errors across the diff, using the lanes below.                                                                                                                         |

The lanes below apply to any AI reviewer:

- **Claude Code:** no review runs automatically in this repository. To ask for a review
  that follows the lanes, run Claude Code locally on the PR branch and ask it to review
  the PR using the AI review lanes in `.github/CONTRIBUTING.md`.
- **GitHub Copilot:** add Copilot as a reviewer from the PR's Reviewers menu. This
  repository does not yet give Copilot instructions that point to the lanes below
  (tracked in #34).

## AI Review Lanes

Instructions for AI reviewers:

1. Read the PR description, the diff, and this file. The `pr-type` marker on the first
   line of the PR description gives the type of work, and the "For Reviewers" section
   lists the lanes to run.
2. If the tool supports subagents, run one subagent per lane, in parallel, each
   reviewing only its lane. Otherwise, review the lanes one at a time.
3. Before reporting a finding, confirm it against the code: it must point to a specific
   `path:line`. Drop findings that cannot.
4. Report each finding as `path:line`, a one-sentence description, and a severity tag
   from the legend below, following the severity rules after the lane table. Report "no
   findings" for a lane that found nothing.
5. Do not open data files, and never quote data values from the console, logs, notebook
   outputs, or other outputs. Do not run code that needs project data.
6. End with a short combined summary: blocking findings first, then the rest.

Lanes 3 and 4 apply when the project processes data or produces tables and figures.

  | Lane                                         | What to check                                                                                                                                                                                                                                                                                                                                                                                      |
  | :------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1. Reproducibility                           | Code runs from a documented entry point (a `just` recipe, a script, or a notebook run top to bottom) without manual steps; paths are relative to the project root (for example with `pathlib.Path`), with no `os.chdir()` or absolute paths; random steps use a seeded generator (`numpy.random.default_rng(seed)`); new dependencies are added with `uv add` and appear in `pyproject.toml` and `uv.lock`, with no `pip install` in code or notebooks. |
  | 2. Code consistency and style                | Follows the Hub's [Coding in Python](https://data.poverty-action.org/software/python/coding-python.html) guidance and the existing code: naming, docstrings, comments, reuse of existing functions instead of duplicated code. Skip issues that ruff already checks.                                                                                                                               |
  | 3. Data integrity                            | Keys are checked (for example `assert not df.duplicated(subset=keys).any()`, or a `pandera` schema); merges state their type (`validate="one_to_one"` or `"many_to_one"` in pandas) and are followed by checks on row counts; changes in N are explained in the PR; missing values are handled explicitly (`pd.NA` or `None`, with documented codes for don't know or refused).                  |
  | 4. Outputs                                   | Every table or figure the PR describes is written by code in the repository, to the project's outputs folder; table and figure titles, labels, and notes are present; the stated sample and specification match the code.                                                                                                                                                                          |
  | 5. Data safety                               | No data files in the diff; notebooks are committed without output cells (a pre-commit hook strips them);       no personal identifiers in code, comments, or the description; raw data is read, never overwritten.                                                                                                                                                                                  |
  | 6. Description vs diff                       | Every claim in the PR description matches the diff; Implementation Notes cover every changed file; the How to Test steps match the change and can be run as written; flag changes the description does not mention, and ticked checks that the diff contradicts.                                                                                                                                   |
  | 7. Downstream impact (fix / maintenance PRs) | Other modules, scripts, and notebooks that import or read the changed functions, datasets, or paths; whether a rename, a new function signature, or a behavior change breaks them silently.                                                                                                                                                                                                        |

Severity rules for AI reviewers:

- ⭐⭐⭐ (blocks approval): changes results or the estimation sample, loses or
  duplicates observations, breaks the code's entry point, modifies raw data, or exposes
  personal identifiers.
- ⭐⭐ (fix now or later): weakens reproducibility or maintainability without changing
  current results, such as a hard-coded path, a missing seed, or an undocumented
  function.
- ⭐ (suggestion): style, naming, or readability.
- ❓ (question): the diff alone does not show whether something is a problem.
- Skip ⛏ nitpicks that a linter would catch.

## Review Comment Legend

Human and AI reviewers tag comments with these markers so authors can tell blocking
issues from suggestions.

  |        | `:code:`                  | Meaning                                                                                                 |
  | :----: | :-----------------------: | :------------------------------------------------------------------------------------------------------ |
  | 😃👍💯 | `:smiley:` `:+1:` `:100:` | I like this, and I want the author to know it. Highlights the positive parts of a review.               |
  | ⭐⭐⭐ |  `:star: :star: :star:`   | Important to fix before the PR can be approved. Includes the reason and a suggested improvement.        |
  |  ⭐⭐  |      `:star: :star:`      | Important to fix, but does not block approval. Can be fixed in this PR or later.                        |
  |   ⭐   |         `:star:`          | Worth considering; a suggestion, not a requirement.                                                     |
  |   ❓   |       `:question:`        | A question that needs a response, with enough context to answer it.                                     |
  |   📝   |         `:memo:`          | An explanatory note or comment that requires no action.                                                 |
  |   ⛏    |         `:pick:`          | A nitpick that requires no change, often a style or formatting preference that a linter should enforce. |
  |   ♻️   |        `:recycle:`        | A refactoring suggestion, with enough context to act on.                                                |

## Report Test Results

After testing a PR, post a follow-up report so the author knows what worked and what did
not. Copy [PR_FOLLOWUP_TEMPLATE.md](PR_FOLLOWUP_TEMPLATE.md), fill it in, and post it as
the body of your GitHub review: Approve if everything worked, Request changes otherwise.
With the GitHub CLI:

```bash
gh pr review <number> --approve --body-file <filled-report>.md          # every step worked
gh pr review <number> --request-changes --body-file <filled-report>.md  # something failed
```

The report has one row per numbered step in the PR's How to Test section, marked worked,
failed, or not run. For failures, give the exception type and message and `file:line`,
never tracebacks, console, or log lines that show data values. AI agents can fill the
report from the reviewer's test run, and can read a posted report to guide the author
through the fixes.

## For Template Maintainers: Keeping in Sync with Stata and R

The PR template, these guides, and the review lanes are ported from
[`ipa-stata-template`](https://github.com/PovertyAction/ipa-stata-template/blob/main/.github/CONTRIBUTING.md),
which keeps the table of Stata, R, and Python equivalents. The default template
(`pull_request_template.md`) must stay identical in the three repositories; the other
files are adapted to Python.

When a PR here changes one of these files, open the matching PR in `ipa-stata-template`
and `ipa-R-template`, or an issue there that links to this PR, and link it in this PR's
Notes section.

When this repository becomes a copier template (#32), these files move to
`template/.github/`, so that projects receive later changes with `copier update`. Keep a
copy of the default template in the root `.github/` for PRs to the template itself.
