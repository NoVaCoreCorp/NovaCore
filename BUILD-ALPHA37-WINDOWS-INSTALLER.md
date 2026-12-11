# Alpha.37 Windows installer build handoff

## Current branch state

This branch contains the isolated Windows installer workflow and its repository entry-point documentation. The complete application source is supplied separately as:

- `Nova-Alpha37-Windows-Test-Build-Source-v5.zip`
- `Nova-Alpha37-Windows-Test-Build-Source-v5.zip.sha256`

The source archive has not been committed to this repository. The workflow validates the SHA-256 sidecar before extracting the source and building the Windows installer.

## Privacy warning

The GitHub repository currently reports **public** visibility. Uploading the source ZIP to this repository makes the Nova application source publicly accessible. Before uploading the source, change the repository to private or use a private repository, unless public source publication is intentional.

## Add the source ZIP

1. Download the v5 source ZIP and its SHA-256 sidecar from the ChatGPT conversation.
2. In GitHub, open `NoVaCoreCorp/NovaCore` and select branch `alpha37-windows-candidate`.
3. Use **Add file → Upload files**.
4. Upload both files without renaming them. Keep them at the repository root.
5. Commit the upload to `alpha37-windows-candidate`.

The push triggers `.github/workflows/build-alpha37-windows.yml`.

## Retrieve the installer

1. Open the repository's **Actions** tab.
2. Open **Build Nova Alpha.37 Windows test package**.
3. Wait for all build steps to pass.
4. Download artifact `Nova-AI-Alpha37-Windows-Test-Package`.
5. Verify the ZIP checksum using the supplied `.sha256` sidecar. Inside the package, verify the installer checksum against `build-manifest.json`.

The Windows runner performs locked dependency installation, the complete Node test suite, internal static security review, high/critical dependency audit, CycloneDX SBOM generation, Vite production build and x64 NSIS packaging. The installer is a per-user test candidate.

## Clean-laptop acceptance

Ollama is not bundled. Install Ollama separately on the target laptop and make the configured `llama3.2:3b` model available before testing local AI. Follow `NOVA-ALPHA37-CLEAN-LAPTOP-INSTALL.md` inside the source archive.

A successful GitHub build is not proof of clean-laptop launch, model connectivity, upgrade/uninstall preservation, Authenticode signing, provider acceptance, Android acceptance or production security acceptance. Those remain separate tests.
