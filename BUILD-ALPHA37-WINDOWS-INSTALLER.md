# Alpha.37 Windows installer build handoff

## Current branch state

This branch contains the Windows installer workflow and its repository entry-point documentation. The complete application source remains in the separately supplied archive:

`Nova-Alpha37-Consolidated-Windows-Test-Candidate.zip`

The source archive has not yet been committed to this repository. The workflow intentionally waits for that exact ZIP filename to be added to this branch.

## Privacy warning

The GitHub repository currently reports **public** visibility. Uploading the source ZIP to this repository makes the Nova application source publicly accessible. Before uploading the source, change the repository to private or use a private repository, unless public source publication is intentional.

## Add the source ZIP

1. Download `Nova-Alpha37-Consolidated-Windows-Test-Candidate.zip` from the ChatGPT conversation.
2. In GitHub, open `NoVaCoreCorp/NovaCore` and select branch `alpha37-windows-candidate`.
3. Use **Add file → Upload files**.
4. Upload the ZIP without renaming it. Keep it at the repository root.
5. Commit the upload to `alpha37-windows-candidate`.

The push triggers `.github/workflows/build-alpha37-windows.yml`.

## Retrieve the installer

1. Open the repository's **Actions** tab.
2. Open **Build Nova Alpha.37 Windows installer**.
3. Wait for all build steps to pass.
4. Download artifact `nova-alpha37-windows-x64-installer-candidate`.
5. Check the SHA-256 value and signature status in `build-manifest.json`.

The Windows runner performs locked dependency installation, all Node tests, the Vite build and the NSIS x64 packaging step. The installer is a per-user setup candidate.

## Clean-laptop acceptance

Ollama is not bundled. Install Ollama separately on the target laptop and make the configured `llama3.2:3b` model available before testing local AI. Follow `NOVA-ALPHA37-CLEAN-LAPTOP-INSTALL.md` inside the source archive.

A successful GitHub build is not proof of clean-laptop launch, model connectivity, upgrade/uninstall preservation, Authenticode signing, provider acceptance, Android acceptance or production security acceptance. Those remain separate tests.
