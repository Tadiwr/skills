---
name: mobile-release-notes
description: Use this to make release notes for the mobile
---
Release notes are an essential part of our workflow as a team. They help us as the engineering team to communicate what has changed in the app with the rest of the team to test. Therefore its crucial for them to be easy for humans to read with minimal cognitive load.

Key terms:
1. Major -> this is a change in the roadmap version of the app, unless I instruct you, this shouldn't change
2. Minor -> these are changes that add a new feature, or a new flow that users will likely easily pick up, like a new screen, modal, section etc
3. Patches -> these are fixes to existing features, or small improvements that users most likely won't notice right away but make a huge difference in the quality of the app

Calculating version number:
- calculate version number by adding the new major, minor and patch changes to the last release version in the main branch in the `app.json` file

### Preparing a release note
1. Create a new document in the `Scrummy Native App` space on JIRA as a child of the `Native App Releases` doc. If it doesn't exist create it first
2. Name the document `Release <random-name>`, the random name should be the name of a relevant rugby player and should be unique. It would be good to pick a player who played very well the previous week
3. Use the following Structure to document the release notes:
   
   Introduction (h2) -> give a quick description of what the release is all about. Keep is very short and avoid technical langauge treat it as customer facing
   
   Minor(number of items) e.g Minor(7) -> list the minor items numbered from 1 to n, if there are none just leave the list blank,
	Patches(number of patches) e.g Patches(7) -> list number of patches
   
   Wording release items: For wording release items, always start with a present tense action like `Adds`, `Fixes`, `Removes`, `Disables` etc, Keep the item short, concise free of jargon, and easy to understand for any human
1. Calculate new version number and rename release `v.<new-sem-ver> <random-player> Release` e.g `v.2.63.11 Cheslin Kolbe` 
2. Save the document and send a message in the #engineering channel that release notes are ready with link to the confluence doc
3. Create a new branch on the `scrummy-mobile-app` repo name it `claude/release/<random-player-name>` and update the version number, and the pull request description should just be I am updating the version number 
4. Send message in #engineering channel that release branch ready to merge
