# NovaCore

## Nova Alpha.37 consolidated Windows test candidate

The source candidate is prepared on branch `alpha37-windows-candidate`.

- Candidate: `2.0.0-alpha.37-ecosystem-webcreator`
- Target: Windows x64 per-user NSIS installer
- Build workflow: `.github/workflows/windows-release.yml`
- Clean laptop installation guide: `NOVA-ALPHA37-CLEAN-LAPTOP-INSTALL.md`
- Build status and known limitations: `NOVA-ALPHA37-CONSOLIDATED-BUILD-STATUS.md`

This is a test candidate, not a production/1.0 release. The Windows installer is produced by the Windows GitHub Actions workflow after the test suite and frontend build pass. Ollama and the local model are separate end-user prerequisites.

See `README-FIRST-ALPHA37.md` for the project overview.
