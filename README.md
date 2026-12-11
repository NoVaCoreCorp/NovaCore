# NovaCore

## Nova Alpha.37 consolidated Windows test candidate

The Windows installer workflow is prepared on branch `alpha37-windows-candidate`. The consolidated application source is distributed as a separate ZIP in the ChatGPT conversation and has **not yet been uploaded to this GitHub branch**.

- Candidate: `2.0.0-alpha.37-ecosystem-webcreator`
- Target: Windows x64 per-user NSIS installer
- Build workflow: `.github/workflows/build-alpha37-windows.yml`
- Upload and build instructions: `BUILD-ALPHA37-WINDOWS-INSTALLER.md`

**Privacy:** this GitHub repository currently has public visibility. Do not upload the source ZIP until the repository is private, unless making the complete source public is intentional.

After `Nova-Alpha37-Consolidated-Windows-Test-Candidate.zip` is added to the root of this branch, GitHub Actions will install the locked dependencies, run the tests, build the frontend and package the Setup.exe. The resulting artifact will be available from the Actions run.

This remains a test candidate, not a production/1.0 release. Ollama and the local model are separate end-user prerequisites. Clean-laptop runtime acceptance, trusted publisher signing, connected-provider acceptance, Android acceptance and independent security review remain separate release gates.
