# dinsesh-builds

Small tools that run on your machine. No signup, no upload.

## Try this first

The [ASL reader](https://dinsesh-builds.github.io/asl-sign-language/) reads 36 fingerspelling signs from a webcam, in the browser.

While training it I got two things wrong. I mirrored the camera feed on one path and not the other, so K and P came out backwards. I also augmented the data before splitting, which put near copies of the same frame on both sides. SplitGuard found 416 test rows out of 2155 with a near duplicate in train. Both bugs are fixed and written up in the repo.

HandGate came out of the same project. It smooths landmarks before the classifier sees them, and has its own [page](https://dinsesh-builds.github.io/handgate/).

## Tools

- [SplitGuard](https://github.com/dinsesh-builds/splitguard) checks a train/test split for near duplicates.
- [PrivacyLint](https://github.com/dinsesh-builds/privacylint) scans a folder for secrets and old commit emails. It reports locations, never the values.
- [RepoHealth](https://github.com/dinsesh-builds/repohealth) checks a public repo against fourteen boring but useful items. All seven of my repos now score full marks.
- [HandGate](https://github.com/dinsesh-builds/handgate) does the landmark smoothing mentioned above.

## Open source

I fixed a CSV export bug in [userFRM/egui-charts](https://github.com/userFRM/egui-charts): the export dialog's data options now reach the export. Issue #4324, PR #4527, merged with 25 CI checks green.

<details>
<summary>Older projects</summary>

- [asl-sign-language](https://github.com/dinsesh-builds/asl-sign-language), the one with the bugs.
- [exam-reminder-ai](https://github.com/dinsesh-builds/exam-reminder-ai), turns notes into practice questions and shows the source sentence under each one.
- [RegainPlus](https://github.com/dinsesh-builds/RegainPlus), an offline Android focus app. Still being built, so expect rough edges.

</details>

If you find a bug, open an issue on that repo. I read them there.
