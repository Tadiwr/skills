---
name: eas-beta-build
description: Use this description to make an EAS Beta build
---

This skill is essential for pushing new builds to Test Flight and Android Beta for people to test. Here are the flows for performing the process

1. Checkout into the release branch for the `scrummy-mobile-v2` repository. 
2. Make sure that release version and release notes have been prepared to avoid making a duplicate release
3. Run `bunx eas build` and follow interactive terminal prompts, make builds for both platforms
4. After both builds are done submit to both app stores `bunx eas submit` , submit the latest release for each
5. Recommend releasing one by one for each version so that if one submission fails you don't have to repeat releasing again and again
6. Send message in the #engineering that app available for testing on TestFlight and Android Beta with the name of the release version and name
