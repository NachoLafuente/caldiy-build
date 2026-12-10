# caldiy-build

GitHub Actions build of [calcom/cal.diy](https://github.com/calcom/cal.diy) (MIT) for a self-hosted install.
Builds the web app and API v2 and pushes them to GHCR. No secrets in the images: database URL and keys are set at run time.

Run: Actions > Build Cal.diy images > Run workflow (or `gh workflow run build.yml -f ref=main`). Also runs on the 1st of each month.
