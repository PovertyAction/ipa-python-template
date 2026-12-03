# IPA Python project template

This template sets up a new Python project with IPA's recommended tools, folder
layout and quality checks already in place. When the template improves later,
you can pull those improvements into your project with one command.

**Contents**

- [Before you start (one-time setup)](#before-you-start-one-time-setup)
- [Create a new project](#create-a-new-project)
- [Get template updates later](#get-template-updates-later)
- [If an update shows a conflict](#if-an-update-shows-a-conflict)
- [Already have a project made from the old GitHub
  template?](#already-have-a-project-made-from-the-old-github-template)
- [Glossary](#glossary)
- [For template maintainers](#for-template-maintainers)

## Before you start (one-time setup)

You need four free tools. Install them once per computer.

  | Tool                                  | What it does                                         |
  | -----------------------------------   | ---------------------------------------------------- |
  | [uv](https://docs.astral.sh/uv/)      | Installs Python and runs the template tool (copier)  |
  | [just](https://just.systems/)         | Runs project shortcuts such as `just get-started`    |
  | [git](https://git-scm.com/)           | Saves versions of your work and applies updates      |
  | [GitHub CLI](https://cli.github.com/) | Puts your project on GitHub (optional but helpful)   |

1. Open a terminal:
   - **Windows:** press the Windows key, type `PowerShell`, and press Enter.
   - **Mac:** press Cmd+Space, type `Terminal`, and press Enter.

2. Copy and paste the line for your computer, then press Enter:

   | Computer | Command                                                       |
   | -------- | ------------------------------------------------------------- |
   | Windows  | `winget install astral-sh.uv Casey.Just Git.Git GitHub.cli`   |
   | Mac      | `brew install uv just git gh`                                 |

3. **Close the terminal and open a new one.** New tools only work in a fresh
   terminal.

4. Check that everything installed. Each command should print a version number:

   ```bash
   uv --version
   just --version
   git --version
   ```

5. If you have never used git on this computer, tell it who you are (use your
   own name and IPA email):

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@poverty-action.org"
   ```

## Create a new project

1. In the terminal, go to the folder where you keep your projects. For example:

   ```bash
   cd ~/Documents
   ```

2. Create the project. Replace `my-project` with the folder name you want (use
   lowercase letters and dashes, no spaces):

   ```bash
   uvx copier copy gh:PovertyAction/ipa-python-template my-project
   ```

3. Answer the questions. Press Enter to accept the suggested answer shown in
   grey.

   | Question         | What to enter                                           | Example                       |
   | ---------------- | ------------------------------------------------------  | ---------------------------   |
   | `project_name`   | Your project's name in plain words                      | `Kenya Cash Transfer Study`   |
   | `project_slug`   | Press Enter to accept the suggestion                    | `kenya-cash-transfer-study`   |
   | `package_name`   | Press Enter to accept the suggestion                    | `kenya_cash_transfer_study`   |
   | `description`    | One sentence about the project (you can leave it blank) | `Analysis of the 2026 survey` |
   | `python_version` | Use the arrow keys to pick, or press Enter for `3.12`   | `3.12`                        |

   You should see a list of green `create` lines, one per file.

4. Go into the new folder and turn on git for it:

   ```bash
   cd my-project
   git init
   ```

5. Set up the project. This installs Python and all packages, which can take a
   few minutes the first time:

   ```bash
   just get-started
   ```

6. Save the first version of the project:

   ```bash
   git add -A
   git commit -m "Create project from IPA Python template"
   ```

   Do not skip this step. Template updates only work in a project that git
   tracks.

   The first commit runs the project's quality checks, which takes a minute. If
   a check fixes a file and the commit stops, run the same two commands again.

7. Optional: put the project on GitHub. The first time, run `gh auth login` and
   follow the prompts. Then run the line below. Replace `my-project` with your
   folder name, and ask your team which GitHub organization to use:

   ```bash
   gh repo create PovertyAction/my-project --private --source . --push
   ```

Your project is ready. Open the folder in VS Code or Positron and see the
project's own `README.md` for day-to-day commands.

## Get template updates later

When the template changes (for example, a security fix or a new check), bring
the change into your project like this. Doing it every month or two is plenty.

1. Open a terminal in your project folder.

2. Save your current work. Updates only run when everything is saved:

   ```bash
   git add -A
   git commit -m "Save work before template update"
   ```

   If git says `nothing to commit`, that is fine. Your work is already saved.

3. Run the update:

   ```bash
   just update-template
   ```

   You will see a list of changed files, for example:

   ```text
    M .copier-answers.yml
    M .pre-commit-config.yaml
   ```

   `M` means the file changed. `.copier-answers.yml` changes on every update. It
   records which template version you now have.

   You may see `Make sure Git >= 2.24 is installed to improve updates.` You can
   ignore it.

4. Look at the changes. In VS Code, open the **Source Control** panel (the
   branch icon on the left) and click each file to see what changed.

5. If any file in the list starts with `UU`, it has a conflict. Go to [If an
   update shows a conflict](#if-an-update-shows-a-conflict) before continuing.

6. Save the update:

   ```bash
   git add -A
   git commit -m "Update from IPA Python template"
   ```

If `just update-template` says `You have unsaved changes`, go back to step 2.

## If an update shows a conflict

A conflict means you and the template both changed the same lines of a file, so
the update needs you to choose which version to keep. Nothing is lost. Both
versions are in the file.

1. Open the file in VS Code. The conflict looks like this:

   ```text
   <<<<<<< before updating
   Your version of the lines
   =======
   The template's new version of the lines
   >>>>>>> after updating
   ```

2. Above the conflict, VS Code shows clickable options:
   - **Accept Current Change** keeps *your* version.
   - **Accept Incoming Change** keeps *the template's* version.
   - **Accept Both Changes** keeps both. Then edit the result by hand.

   If you are unsure, keep your own version (**Accept Current Change**), finish
   the update, and ask a colleague later.

3. Repeat for every conflict. To check that none remain, search the project for
   `<<<<<<<` (press Ctrl+Shift+F, or Cmd+Shift+F on a Mac). No results means you
   are done.

4. Save the update:

   ```bash
   git add -A
   git commit -m "Update from IPA Python template"
   ```

**To undo the whole update** and go back to how things were before you ran it:

```bash
git reset --hard HEAD
git clean -fd
```

> **Warning:** these two commands permanently delete every change since your
> last commit, including new files. This is safe right after
> `just update-template`, because the update only starts once all your work is
> saved. Do not run them if you have made other changes since.

## Already have a project made from the old GitHub template?

Projects created with GitHub's green **Use this template** button are not linked
to the template yet. Link one once, and from then on `just update-template`
works.

1. Open a terminal in your project folder and save your work:

   ```bash
   git add -A
   git commit -m "Save work before linking to template"
   ```

2. Find your package folder name: it is the folder inside `src/` (for example,
   `src/kenya_survey`). If your project has no `src/` folder, accept the
   suggested answer.

3. Run this command. The `.` at the end means "this folder":

   ```bash
   uvx copier copy --overwrite gh:PovertyAction/ipa-python-template .
   ```

   Answer the questions as in [Create a new project](#create-a-new-project). For
   `package_name`, type the folder name from step 2.

4. Prepare the changes for review. This hides differences in invisible
   line-ending characters, so you only see real changes:

   ```bash
   git add --renormalize .
   git add -A
   ```

5. Copier replaced the template's files with their newest versions. That may
   undo changes you made, for example to the packages listed in `pyproject.toml`
   or to `README.md`. Open the VS Code **Source Control** panel (the branch icon
   on the left) and click each file under **Staged Changes** to compare old and
   new:
   - Where the new version is fine, leave it.
   - Where you want your old version back, right-click the file and choose
     **Unstage Changes**. Then right-click it again under **Changes** and choose
     **Discard Changes**.
   - The template adds example files, `src/<package_name>/example.py` and
     `tests/test_example.py`. Delete them if you do not want them.

6. Check that the project still works, then save:

   ```bash
   just venv
   just test
   git add -A
   git commit -m "Link project to IPA Python template"
   ```

## Glossary

- **Template:** a starting set of files for new projects. This repository is
  one.
- **copier:** the tool that creates a project from the template and later
  applies template updates. You run it through `uvx`, so you never install it
  yourself.
- **`.copier-answers.yml`:** a small file in your project that records your
  answers and which template version you have. Do not edit or delete it.
- **Commit:** a saved snapshot of your project in git. You can always go back to
  one.
- **Conflict:** the template and you changed the same lines. You pick which
  version to keep.
- **`just` recipe:** a named shortcut, such as `just test`. Run `just` on its
  own to list all of them.

## For template maintainers

This section is for people who change the template itself.

### How the repository is organized

```text
├── copier.yml          # the questions copier asks, and copier settings
├── template/           # every file a new project gets
│   ├── pyproject.toml.jinja
│   ├── src/{{ package_name }}/
│   └── ...
└── .github/workflows/template-ci.yml   # renders the template and tests the result
```

- Files ending in `.jinja` are filled in with the user's answers. For example,
  `{{ project_name }}` becomes `Kenya Cash Transfer Study`, and copier removes
  the `.jinja` suffix. All other files are copied as they are.
- Use `.jinja` only where a file needs an answer. Files like the `Justfile` and
  GitHub workflows use `{{ }}` for their own purposes and must stay plain.
- To add a question, add it to `copier.yml` and use it in a `.jinja` file.
  Existing projects get asked the new question on their next update.

### Test a change locally

Commit your change first, because copier reads the committed template. Then
render a throwaway project and run its checks:

```bash
uvx copier copy --defaults --vcs-ref HEAD -d project_name="Test Project" "$PWD" ../test-project
cd ../test-project
git init -q && git add -A && git commit -qm init
just get-started
just check-all
```

Use `"$PWD"` (the full path to this folder), not `.`. Copier saves the path in
`.copier-answers.yml`, and with `.` a later update would look for the template
inside the test project.

To test the update path, render from an older commit
(`--vcs-ref <older-commit>`), commit the result, then run
`uvx copier update --defaults --vcs-ref HEAD` inside it.

### Release a new template version

`just update-template` pulls the newest **tag**, not the newest commit. After
merging changes to `main`, tag a release so projects receive it:

```bash
git switch main && git pull
git tag v1.1.0
git push origin v1.1.0
```

Use [semantic versioning](https://semver.org/): raise the first number for
changes that need manual work in projects, the second for new features, and the
third for fixes.

### Why copier

We compared ways to keep projects in sync with their template. The deciding
question was how an existing project pulls in later template changes.

  | Option                         | Can existing projects pull updates? | Notes                                                                                            |
  | ----------------------------   | ----------------------------------- | --------------------------------------------------------------------------------------           |
  | GitHub "Use this template"     | No                                  | One-time copy with no link back to the template                                                  |
  | cookiecutter                   | No                                  | Creates projects only                                                                            |
  | cruft (on top of cookiecutter) | Yes                                 | Applies template diffs as patches; weaker conflict handling; needs `{{cookiecutter.x}}/` folders |
  | **copier**                     | **Yes, built in**                   | 3-way merge with inline conflicts, records answers, works for any language, runs with `uvx`      |
