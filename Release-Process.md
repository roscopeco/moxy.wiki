# Release process (to Maven Central)

**This page is intended for Ross to remember how to go about making releases**

Releases to Maven Central are done via Nexus, using the Sonatype Nexus-Staging Maven plugins. We currently deploy release versions only, although the scope is there to do snapshots to Sonatype's snapshot repository if we need.

## Version numbers

As usual for my projects, odd numbered minor versions are development/snapshots, and even numbered minors are release.

## settings.xml

`~/.m2/settings.xml` should look like:

```xml
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>[JIRA-USERNAME]</username>
      <password>[JIRA-PASSWORD]</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>gpg</gpg.executable>
        <gpg.passphrase>[GPG-PASSPHRASE]</gpg.passphrase>
      </properties>
    </profile>
  </profiles>
</settings>
```

Obviously GPG will need the relevant keys installed (Releases are signed with Ross' key).

## POM

The project POM is all set up for deploying releases. It's currently done manually, though it may be integrated into Travis at some point (i.e. release when a Git tag is pushed).

The profile used for release is called, predictably enough, `release`. 

To deploy a release, the process is:
* Be on develop

    `# git checkout develop`

* Pull

    `# git pull`

* Merge feature branch(es) as planned for release

    `# git merge --no-ff feature/<whatever> origin/develop`

* Test, test, test

    `# mvn clean test`

* Checkout master:

    `# git checkout master`

* Pull

    `# git pull`

* Test, test, test.

    `# mvn clean test`

* Merge develop:

    `# git merge --no-ff develop origin/master`

* Version roll in pom:

    `# mvn versions:set -DnewVersion=0.XX"`

* Test again for paranoia/safety:

    `# mvn clean test`

* Update `README.md` and `CHANGELOG.md` with new release version.

* Git commit and push:

    `# git commit -a -m "Version roll release 0.XX"`

    `# git push origin master`

* Check Travis/Sonar, fix if necessary.

* Git tag/push:

    `# git tag -a v0.XX`

    `# git push origin v0.XX`

* Deploy:

    `# mvn clean deploy -P release`

* Checkout develop and pull

    `git checkout develop`
    `git pull origin master`

* Version roll in pom:

    `# mvn versions:set -DnewVersion=0.XX+1-SNAPSHOT"`

* Git commit and push:

    `# git commit -a -m "Version roll 0.XX+1-SNAPSHOT for development"`

    `# git push origin develop`

To deploy the current SNAPSHOT, simply `mvn clean deploy` on develop after all testing etc. This will deploy to Sonatype's snapshot repository at https://oss.sonatype.org/content/repositories/snapshots . We may eventually switch to doing this automatically for a nightly build or something.

**Note** that this process will likely change once we get toward 1.0, when we'll bring in some branching to allow us to do the usual fixes and features to a product in general release...