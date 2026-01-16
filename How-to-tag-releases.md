Note to self on how to tag releases because I keep forgetting.

- Update KeyBindProfiles.toc (and other code). Make all changes you want.
> Update toc
> Update changelog
- Push commits like normal (doesn't have to be in a branch but can be).
- If in branch, merge branch to master first.
- git tag -a 1.1.10-release -m "Message"
- git push origin 1.1.10-release
- It will get deployed automatically in CurseForge, WowInterface and addons.wago.io