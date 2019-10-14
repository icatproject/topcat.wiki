Here is the process that I follow when releasing a new version of Topcat. I do not use the maven release plugin (this hasn't been used for Topcat since the very early days).

First, update the version in `pom.xml` (normally, by removing the `-SNAPSHOT` suffix).
The version is also used in the following files, and needs to be changed there as well:

  * `Vagrantfile`
  * `ci/travis.rb`
  * `src/site/markdown/release-notes.txt` - here, I think it is useful to add the release date.

Commit these changes to git.
Tag this is a release point:

```
git tag 2.4.5
git push origin --tags
```

(I inherited the practice of just using the version number as the tag name, rather than say `version-2.4.5`.)

Before attempting to deploy the release (or indeed any snapshot) to icatproject.org, ensure that your `settings.xml` is present and correct, with your login credentials for the icatproject github. It should exist as `~/.m2/settings.xml`, but sometimes it seems to get removed.

```
<settings>
  <servers>
    <server>
      <id>repo.icatproject.org</id>
      <username>br54</username>
      <password>HIDDEN</password>
    </server>
  </servers>
</settings>
```

I do an initial maven build in Vagrant ssh:

```
vagrant@vagrant-ubuntu-trusty-32:~/.m2$ cd /vagrant
vagrant@vagrant-ubuntu-trusty-32:/vagrant$ mvn clean install site jsdoc3:jsdoc3 --log-file mvn-log.txt
```

(logging mvn output to a file makes it easier to find the URL for the distro zip after the deployment; use `tail -f` in another window to see 'live' output).

Check that the distro zip exists (under `target/`) and that `target/site/index.html` etc. are sensible. The Release Notes should be up to date, and the REST API and Javadoc links should work.

If all is well, deploy the distro on icatproject.org by doing:

```
vagrant@vagrant-ubuntu-trusty-32:/vagrant$ mvn clean install site jsdoc3:jsdoc3 deploy site:deploy --log-file mvn-log.txt
```
Go to the Topcat releases page (directory list) in icatproject.org and confirm that the new version is there.

Now announce the new release:
  * Log into [Wordpress](http://icatproject.org/wp-login.php); go to Pages, page through list to Current Releases page
  * In Wordpress, update Current Releases: change the version of topcat in there
    (and check the link again)
  * send an email to icatgroup announcing the new release.
    (Go to icatgroup mail page from icatproject.org, etc.)

Finally, set up git for the next snapshot; e.g. after releasing 2.4.4, I did:
  * `pom.xml`: replaced 2.4.4 with 2.4.5-SNAPSHOT
  * `Vagrantfile`: ditto
  * `travis.rb`: ditto

and commit these changes into git. (Make sure you have tagged the previous commit with a version tag!)
