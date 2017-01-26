# Overview

* The project is using http://semver.org as a versioning scheme
* All releases are done from `master` branch 
* Release tag 
  * must be formatted as `v<version>` - for example `v1.2.3`, `v0.12.1` (use `git tag -n -l v*` to view all tags)
  * must be signed with a key that is not expired on the date of release
  * must have a 1 line message, summarizing the release - typically that would be the title of the release notes entry
* Bintray is where we manage the version and push to Central Repo

# Steps
Once setup, the release procedure is:

1. Start from a `master` on a snapshot version
2. Update `README.md` and `RELEASENOTES.md` and commit
3. Perform a preflight upload `gradlew clean artPub --scan` and eyeball the results
   * https://oss.jfrog.org/webapp/#/artifacts/browse/tree/General/oss-snapshot-local/io/github/ddimtirov/nuggets
   * https://oss.jfrog.org/webapp/#/builds/nuggets
   * the Gradle build scan URL has been printed on the console
4. Bump the version in `gradle.properties` to release. Commit with message such as `Bump version to 0.2.0`
5. Tag the commit with signed tag `git tag v0.2.0 -s -m 'Release v0.2.0 - Functions, small improvements in Extractors'`
6. Release to Artifactory OSS and Bintray `gradlew artPub binUp` check the propagation to OSSRH and Central:
   * https://oss.jfrog.org/webapp/#/artifacts/browse/tree/General/oss-release-local/io/github/ddimtirov/nuggets
   * https://oss.jfrog.org/webapp/#/builds/nuggets
   * https://bintray.com/ddimitrov/oss/nuggets
   * https://oss.sonatype.org/content/repositories/releases/io/github/ddimtirov/nuggets/
   * http://repo1.maven.org/maven2/io/github/ddimtirov/nuggets/
7. Bump the version in `gradle.properties` to the next minor version snapshot. Commit with message such as `Bump version to 0.3.0-SNAPSHOT`. Push `master` to Github
8. Edit the version on Github: https://github.com/ddimtirov/nuggets/releases
   * Confirm that the tag has a `Verified` badge and when you hover you can see details about the signer
   * Copy title summary from `RELEASENOTES.md`, edit as needed
   * Copy javadoc and bintray links from prev release, update versions
   * Upload binary, sources and javadoc artifacts from the build directory
   * Save and verify all links are not broken
7. Update the Bintray metadata
   * Add version description in the metadata 
   * Copy the latest `README.md` removing the badges
   * Confirm that the Git release notes are showing and links are not broken
8. Go back to work

# Prerequisites
In order for the procedure above to work, the following prerequisites need to be met:

* The `~/.gradle/gradle.properties` needs to define the following
  ```
bintrayUsername=...
bintrayKey=132120398102938abcdefg109381092380192a09809809809c8098b098098e09

ossrhToken=afdsjlkf:lfskjfdlksjfdlksjdflksdjf/kd/jflkdsjflkdsjfj
ossrhToken.user=afdsjlkf
ossrhToken.pass=lfskjfdlksjfdlksjdflksdjf/kd/jflkdsjflkdsjfj
```
* You need to have set up a default PGP key in Git (consider using subkeys)
  ```
$ gpg --gen-key
gpg (GnuPG) 1.4.20; Copyright (C) 2015 Free Software Foundation, Inc.
...
Please select what kind of key you want: RSA and RSA 
What keysize do you want? (2048) 4096
Key is valid for? (0) 1y
Real name: Dimitar Dimitrov
Email address: dimitar.dimitrov@gmail.com
Comment: OSS Code Signing for 2017
gpg: key 0x6DAEB65E20F45EED marked as ultimately trusted

$ git config --global user.signingkey 0x6DAEB65E20F45EED
```
* Your key needs to be imported in Github
  * gpg --armor --export 0x6DAEB65E20F45EED
  * Go to https://github.com/settings/keys and paste the output