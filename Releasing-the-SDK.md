This is intended for the SDK developers.

### Prerequisites

The machine where this is done should have the following setup:
   * The `gpg` tool installed and configured as per the following [GitHub article](https://help.github.com/articles/generating-a-new-gpg-key/). 
   * A `gpg` key has been generated and distributed to the relevant key servers
        ```sh
        gpg --keyserver keyserver.ubuntu.com --send-key [uid]
        ```
   * The `gpg` key is linked to your GitHub account as per the following [GitHub article](https://help.github.com/articles/adding-a-new-gpg-key-to-your-github-account/).
   * The installed `gpg` key is referenced in `pom.xml` in the `plugins` section.
        ```xml
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-gpg-plugin</artifactId>
            <version>1.6</version>
            <executions>
               <execution>
                    <id>sign-artifacts</id>
                    <phase>verify</phase>
                    <goals>
                       <goal>sign</goal>
                    </goals>
               </execution>
            </executions>
            <configuration>
               <keyname>[user] &lt;[email address]&gt;</keyname>
            </configuration>
        </plugin>
        ```
   * ~/.m2/settings.xml with the Sonatype credentials and your GitHub credentials:

        ```xml
        <settings>
            <servers>
                <server>
                    <id>ossrh</id>
                    <username>[sonatype-user]</username>
                    <password>[sonatype-password]</password>
                </server>
                <server>
                    <id>github</id>
                    <password>[github-token]</password>
                </server>
            </servers>
        </settings>
        ```

### To do a release:

0. Get the latest code.

     ```sh
    cd currencycloud-java
    git checkout master
    git pull
    ```

0. Make sure there are no uncommited changes: `git status`. (If there are: commit, stash or revert them.)
0. Make sure there are no SNAPSHOT dependencies in `pom.xml`:

    ```sh
    cat pom.xml | grep SNAPSHOT   # this should output exactly one SHAPSHOT version: this library's.
    ```

0. Work on a new branch `maven-release`. This is optional. It will make reverting easier if anything goes wrong, but adds one additional clean-up step at the end: 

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
0. Clean up & wrap up (if you worked on a new `release` branch; otherwise just skip this step entirely):

    ```sh
    git checkout master
    git merge maven-release
    git branch -d maven-release
    git push
    git push origin :maven-release   # delete the branch at GitHub that was pushed by the release plugin
    ```

---

### If it fails

If anything goes wrong when doing `mvn release` above, you can either:
* fix the problem and re-run the `mvn` command (it should pick up from where it failed), or
* do this to clean up (assuming the `maven-release` branch was used; otherwise it's a bit more complicated) and start over:

    ```sh
    mvn release:clean
    git checkout master
    git branch -D maven-release    # delete the branch
    git tag -d currencycloud-java-X.Y.Z  # delete the tag; replace X.Y.Z with the actual version number
    git push origin :maven-release     # delete the branch from GitHub
    git push origin :currencycloud-java-X.Y.Z   # remove the tag from GitHub; replace X.Y.Z with the actual version number
    ```
* If you receive a [`Inappropriate ioctl for device`](https://github.com/keybase/keybase-issues/issues/1712) error during the release process, ensure you have directed the `gpg` terminal output correctly using the following command:
    ```sh
    export GPG_TTY=$(tty)
    ```