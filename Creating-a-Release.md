# Releasing code

DShell uses the package [pub_release](https://pub.dev/packages/pub_release#-analysis-tab-) (written in DShell) to create releases.

Start by installing pub_release.

```bash
pub global activate pub_release
```
Commit and push all of you code changes.

pub_release performs the following tasks
* Incrementing the version no.
* formatting code
* generating release notes
* checking that all code is committed
* pushing the release
* git tagging the release with the new version no.
* publishing the the new release to pub.dev

Run pub_release

```bash
cd ..../dshell
pub_release
```

Answer the questions asked.

Job done.

