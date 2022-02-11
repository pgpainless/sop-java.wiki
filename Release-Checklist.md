* Update `CHANGELOG.md` and dependency version in `README.md`
* Check if code is in good shape -> `gradle check javadocAll`
* Stable release? -> `git checkout -b release/X.Y`
* Set the version in `version.gradle`. Don't forget to set `isSnapshot = false`
* `export SOP_VERSION=X.X.X`
* create commit: `git commit -a -S -m "SOP-Java $SOP_VERSION"`
* create signed tag: `git tag -s $SOP_VERSION -m "SOP-Java $PGPAINLESS_VERSION"`
* clean the repository: `git clean -x -d -f`
* release to maven central: `gradle publish publishToMavenLocal`
* start next snapshot by bumping version in `version.gradle` and setting `isSnapshot = true`
* push to the repository: `git push && git push --tags`