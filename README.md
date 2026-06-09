# Panic Lab Public Releases

This repository publishes public Panic Lab distribution assets for hackathon
review. It intentionally does not contain the private source code.

## Downloads

Use the latest GitHub Release for the current macOS app build:

https://github.com/jkaunert/panic-design-releases/releases/latest

Each release includes:

- a zipped `PanicLab.app` bundle
- a SHA-256 checksum file
- release notes linking the binary back to the private source tag and commit

The app is distributed for judging as a zipped macOS app bundle. It is not yet
Developer ID notarized, so macOS may require the standard explicit-open flow for
unsigned or ad-hoc signed apps.

## Public Web Deployment

The current public web deployment is:

https://panic-design.pages.dev

The website renders schema-backed Panic Profiles, Panic Reports, Panic Cards,
and portable artifact imports without needing private app state.

## Release Automation

Tagged builds are produced by the private source repository and published here
through GitHub Actions. The public release assets are generated artifacts only.
