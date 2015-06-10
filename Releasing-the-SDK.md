This is intended for the SDK developers.

### Prerequisites

0. The machine where this is done should have the following setup:
   * The `gpg` tool installed and a key that is referenced in `pom.xml` configured.
   * ~/.m2/settings.xml with the Sonatype credentials:

        ```xml
        <settings>
            <servers>
                <server>
                    <id>ossrh</id>
                    <username>[sonatype-user]</username>
                    <password>[sonatype-password]</password>
                </server>
            </servers>
        </settings>
        ```

0. There should be no SNAPSHOT dependencies in `pom.xml`

### To do a release:

0. Get the latest code.

     ```sh
    cd currencycloud-java
    checkout master
    git pull
    ```

0. Make sure there are no uncommited changes: `git status`. (If there are: commit, stash or revert them.)
0. Work on a new branch `maven-release` for easier revert when anything goes wrong (optional): 

    ````git checkout -b maven-release````

0. Bump the project version and push to staging repository (wait for the `prepare` command to finish before running `perform`):

    ```sh
    mvn release:prepare  # Use default values for versions and tag when prompted. This will also create a tag and push to GitHub.
    mvn release:perform  # This will ask for the GPG passphrase the first time it is run.
    ```

0. Log in to [Sonatype Nexus](https://oss.sonatype.org).
0. Click **Staging Repositories** under **Build Promotion** in the left navigation.
0. In the list in the main panel, find the staged repository (should be very recently updated, with a name resembling *comcurrencycloud-****).
0. Click the **Close** button above the list; write eg. "Releasing CurrencyCloud-Java <version>" as the comment.
0. Click the **Release** button above the list (click **Refresh** if **Release** is disbled); make sure "Automatically drop" is checked; write eg. "Releasing CurrencyCloud-Java <version>" as the comment.
0. Hurrah, the release is done!
0. Just to be sure, check if the latest release is available at [here](https://oss.sonatype.org/content/repositories/releases/com/currencycloud/currencycloud-java/currencycloud-java/).
0. Clean up (if you worked on a new `release` branch), wrap up:

    ```sh
    git checkout master
    git merge maven-release
    git branch -d maven-release
    git push
    git push origin :maven-release   # delete the branch at GitHub that was pushed by the release plugin
    ```

---

### If it fails

If anything goes wrong in point 4. above, do this to clean up (assuming the `maven-release` branch was used; otherwise it's a bit more complicated):

```sh
mvn release:clean
git checkout master
git branch -D maven-release    # delete the branch
git tag -d currencycloud-java-X.Y.Z  # delete the tag; replace X.Y.Z with the actual version number
git push origin :maven-release     # delete the branch from GitHub
git push origin :currencycloud-java-X.Y.Z   # remove the tag from GitHub; replace X.Y.Z with the actual version number
```

### Maven settings file
0. `$ touch ~/.m2/settings.xml`
0. Update ~/.m2/settings.xml with the following structure
```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
        <server>
            <id>ossrh</id>
            <username>[sonatype-user]</username>
            <password>[sonatype-password]</password>
        </server>
    </servers>
</settings>
```

