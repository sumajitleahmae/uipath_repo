# Exporter Automation

UiPath Windows automation that opens the Kaggle dataset page, downloads the dataset as a ZIP, and moves the downloaded archive into a local export folder.

## Project details

| Property | Value |
|---|---|
| UiPath project | `Exporter_Automation` |
| Framework | Windows |
| Expression language | Visual Basic |
| Entry workflow | `Main.xaml` |
| Studio version | UiPath Studio 26.10.0 |
| Dataset | [Santa 2026 Verified Frontier Programs](https://www.kaggle.com/datasets/zhurunda/santa-2026-verified-frontier-programs) |
| GitHub repository | [sumajitleahmae/uipath_repo](https://github.com/sumajitleahmae/uipath_repo) |
| Default branch | `main` |

## What the automation does

1. Opens the Kaggle dataset page in Chrome.
2. Clicks the dataset-level **Download** button.
3. Clicks **Download dataset as zip**.
4. Waits for the new downloaded archive to finish.
5. Detects the newly created file matching `archive*.zip`, including names such as:
   - `archive.zip`
   - `archive (1).zip`
   - `archive (2).zip`
6. Preserves the downloaded filename.
7. Moves the archive into:

```text
C:\Users\sumaj\Downloads\KaggleExports
```

The workflow ignores older `archive*.zip` files by comparing their timestamps with the start of the current run.

## Prerequisites

- UiPath Studio Desktop with the project opened from:

  ```text
  C:\Users\sumaj\UiPath\Exporter_Automation_Local
  ```

- Google Chrome.
- A signed-in Kaggle browser session with access to the dataset.
- Git for Windows, if using Git source control. Git for Windows 2.54.0 is installed on the development machine.

Do not put Kaggle, GitHub, or personal access tokens in workflow files or in this README.

## Run the workflow in Studio

1. Open the project in UiPath Studio.
2. Confirm that Chrome is available and Kaggle is signed in.
3. Open `Main.xaml`.
4. Save any changes.
5. Validate and build the project before a runtime test.
6. Run or debug `Main.xaml`.
7. Check `Downloads\KaggleExports` for the resulting `archive*.zip` file.

## Validate and build from PowerShell

From the project directory:

```powershell
Set-Location "C:\Users\sumaj\UiPath\Exporter_Automation_Local"

uip rpa validate `
  --file-path "Main.xaml" `
  --project-dir "." `
  --output json

uip rpa build "." --output json
```

For a debug run after validation and build:

```powershell
uip rpa debug start `
  --file-path "Main.xaml" `
  --project-dir "." `
  --skip-build `
  --output json
```

A successful debug result should report:

```text
output: Session ended
errors: []
debugState: Completed
```

## Git source control from UiPath Studio

The project is connected to:

```text
https://github.com/sumajitleahmae/uipath_repo.git
```

### 1. Save, validate, and test

Before committing a workflow change:

1. Save the workflow.
2. Validate the project.
3. Build the project.
4. Test the workflow when the change affects runtime behavior.

The required quality gates are:

- `uip rpa validate` reports no errors.
- `uip rpa build` succeeds.

### 2. Open Source Control

Open the **Source Control** panel in UiPath Studio. The panel shows modified files, staging controls, commit actions, synchronization actions, and branch history.

You can also use the branch/status control in the Studio status bar to access Git actions.

### 3. Review and stage files

Review the changes before committing:

- Stage `Main.xaml` when the workflow changes.
- Stage `.objects/` changes when Object Repository targets change.
- Stage `.screenshots/` changes when target screenshots are intentionally updated.
- Stage `.settings/` changes when Studio settings change.
- Do not stage `.local/`; it contains generated local state and is excluded by `.gitignore`.

### 4. Commit with a descriptive message

Use a message that describes the functional change. Examples:

```text
Update Kaggle archive detection and export handling
Add Kaggle ZIP download menu action
Fix Kaggle menu target timing
Improve dataset export folder handling
```

Use **Commit** for a local commit, or **Commit and Push** to commit and publish in one step.

### 5. Push to GitHub

If you committed locally:

1. Open the Source Control panel or branch/status menu.
2. Select **Push**.
3. Confirm that the destination is `origin/main`.
4. Complete GitHub authentication if prompted.

The repository-owner account is `sumajitleahmae`. Git Credential Manager stores GitHub credentials in Windows Credential Manager.

### 6. Confirm synchronization

After pushing, confirm that:

- The working tree has no unintended changes.
- The branch is synchronized with `origin/main`.
- The new commit appears in the Source Control history and on GitHub.

## Recommended branch workflow

For a small, isolated change, commit directly to `main` after validation and testing.

For a larger change:

1. Open **Manage Branches**.
2. Create a feature branch, such as `feature/archive-handling`.
3. Make and test the workflow changes.
4. Commit and push the feature branch.
5. Merge it into `main` after review.

## Files and folders

Tracked project files include:

- `Main.xaml`
- `project.json`
- `project.uiproj`
- `.objects/`
- `.screenshots/`
- `.settings/`
- `entry-points.json`
- Project instruction and documentation files

Generated local files under `.local/` are intentionally excluded from Git.

## Troubleshooting

### Kaggle redirects to Login or Register

Sign in to Kaggle directly in the open Chrome window, then rerun the workflow. Do not paste credentials into chat or workflow files.

### ZIP is not found

Check whether Chrome created an `archive*.zip` file in `Downloads`. The workflow only moves an archive created after the current run began.

### GitHub returns HTTP 403

Confirm that Git Credential Manager is signed in with the account that has write access to `sumajitleahmae/uipath_repo`.

### UiPath reports a LiteDB reference-cache error

Close and reopen UiPath Studio, reopen the local project, and retry after Studio recreates its generated project cache. Do not commit `.local/` files.

## Safety notes

- Do not publish the UiPath package to Orchestrator unless explicitly required.
- Do not commit secrets, passwords, tokens, or private credentials.
- Review staged files before every commit and push.
