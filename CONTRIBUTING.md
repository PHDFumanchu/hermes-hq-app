# Contributing to Hermes HQ

Thanks for helping. Bug reports, ideas and code are all welcome. Everyone here follows the
[code of conduct](CODE_OF_CONDUCT.md).

## Reporting a bug or asking for something

Open an issue. Say what you did, what you expected and what happened, and which device, app build and Hermes
version you're on. Screenshots help. Never paste passwords, tokens or your gateway's address.

Both issue forms have a required box that puts anything you post in the issue (a patch, a snippet, a design) under
the [Contributor License Agreement](CLA.md). An issue opened without it, for example through the API, is closed by
a bot until the line is added.

## Which app

This repository holds two apps. **HQ 2**, in [`v2/`](v2/), is the current app for iPhone, iPad, Mac, Windows, Linux and
Android. New features go there. The **original app** is everything else at the top level, with its Windows version in
`windows/`. Say in the form which app you changed.

## Before you write code

| Your change | What to do |
| --- | --- |
| A bug fix | Open a pull request. Link the bug if there is one. |
| Small polish, wording or a translation | Open a pull request. |
| A new feature, page or option | Open an [idea](../../issues/new?template=idea.yml) first and wait for the **approved** label. A check looks for it. |

This keeps you from spending days on something HQ won't take.

## Pull requests

1. **Sign the CLA once.** The first time you open a pull request, a bot asks you to agree to the
   [Contributor License Agreement](CLA.md) by leaving a comment. You keep the copyright in your work; the CLA lets the
   project ship it, including in the official App Store app.
2. **One change at a time.** A small pull request is looked at sooner. Split a big one into steps that each work alone.
3. **Fill in the form.** It asks what changed, what kind of change it is, which devices it touches, how you tested it and
   what it looks like. HQ 2 changes also follow [the HQ 2 page](v2/CONTRIBUTING.md), which has examples.
4. **Add a release note.** For HQ 2 it is a small file in [`v2/release-notes/next/`](v2/release-notes/next/README.md).
   For the original app, one sentence in the form is enough.
5. **For iPhone and iPad in HQ 2,** put your change in its own folder in
   [`v2/native/changes/`](v2/native/changes/README.md). Please don't add to the list in `workspace.py`.
6. **Test it,** and add tests for what you change. HQ 2's commands are on its page. For the original app, run
   `scripts/build.sh test <simulator-id>` on a freshly created simulator. The stand-in gateways in `scripts/fixtures/`
   let the end-to-end tests run without a real Hermes.
7. **Follow the code around you.** In the original app, that is Swift 6 with main-actor isolation by default, non-UI code
   in `HermesKit/` and UI in `App/`. `docs/ARCHITECTURE.md` explains its layout.
8. **Write for people.** The app's wording is short, plain and specific. Match it in anything a user will see.

Using a coding agent is fine. You answer for what it writes, so read it and try it yourself first. The `AGENTS.md` files
tell agents the rules for each part.

## What happens next

- **Checks run.** They build and test the parts you touched. **Checks passed**, **PR form**, **leak-check** and the CLA
  must be green. On your first pull request, they wait until the owner starts them.
- **Labels appear** for the area and size.
- **It is reviewed.** You may get questions, or small edits made for you.
- **It lands.** Code reaches `main` through a sync, not the merge button. You get a comment, the **landed** label and credit
  as co-author, and your pull request is then closed. Closed with that label means your work is in.
- **It ships.** When a build goes out with it, you get one more comment with the build number.

## Privacy

This repository is public, so nothing personal goes into it: no real names, email addresses, phone numbers, chat
text, hosts or keys, in code, tests, comments, screenshots or commit messages. Use made-up stand-ins (`example.com`,
`/Users/me`, `tail1234`, 555-01xx numbers). A check runs on every pull request; run it yourself with
`python3 .github/scripts/leak_check.py`. If you spot personal information already here, report it privately (see
Security below) instead of quoting it in an issue.

## Security

The full policy is in [SECURITY.md](SECURITY.md).

If you find a security problem, don't open a public issue. Use GitHub's
[private vulnerability reporting](../../security/advisories/new) for this repository instead.

## Name and icons

Forks are welcome under the license, but a fork you publish must use its own name and icon.
See [TRADEMARKS.md](TRADEMARKS.md).
