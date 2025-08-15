:note-caption: :information_source:
:tip-caption: :bulb:
:warning-caption: :warning:

= LRA release procedure

This page provides all instructions to release LRA from its `main` branch.

== Intro

The LRA release procedure is semi-automated. It's expected to be run "manually" on a local machine. Most steps are automatised by the shell script https://github.com/jbosstm/narayana/blob/main/narayana-release-process.sh[narayana-release-process.sh]. LRA is always released from the <<branch-release-main,main branch>>.

WARNING: To release LRA, access to Red Hat's internal systems is needed (e.g. VPN connected, permissions for https://repository.jboss.org/nexus[jboss nexus], etc.).

[[branch-release-main]]
== Release of LRA *main* branch

=== Prerequisites

The local environment where the release will take place has to satisfy several prerequisites.

* There should not be any issue tracker in the JBTM project, related to LRA, with priority `blocker`
** Use the following query to check this requisite
+
[source,sh]
----
project = JBTM AND priority = Blocker AND component = LRA AND resolution = Unresolved
----
** In case there are blockers, discuss them with the team
* Ensure LRA's GitHub Actions run successfully without any issue
* Ensure that JDK17 or higher (`java -version`) is used
* Ensure `$JAVA_HOME` is set up (it is needed for the idlj generation)
* Ensure that the user running the release script has permissions to push Narayana's artifacts to https://repository.jboss.org/nexus[https://repository.jboss.org/nexus]
** Maven's `settings.xml` should have the credentials defined for https://repository.jboss.org/nexus[jboss nexus]
** To do so, the server with id `jboss-releases-repository` should be defined in `~/.m2/settings.xml`
+
[source,xml]
----
<settings>
  <servers>
    <server>
      <id>jboss-releases-repository</id>
      <username>[username for jboss nexus connection]</username> <! e.g. ochaloup@redhat.com -->
      <password>[token for jboss nexus connection]</password>
    </server>
  </servers>
</settings>
----
** `username` and `token` can be obtained through https://repository.jboss.org/nexus[Nexus]
* Ensure that Maven's `settings.xml` includes the following profile:
+
[source,xml]
----
<settings>
  <profiles>
    <profile>
      <id>release</id>
      <activation>
        <property>
          <name>release</name>
        </property>
      </activation>
      <properties>
        <gpg.useagent>true</gpg.useagent>
        <gpg.keyname>...replace with your key's ID...</gpg.keyname>
      </properties>
    </profile>
  </profiles>
</settings>
----
* Ensure that your `.bashrc`/`.zshrc` includes `export GPG_TTY=$(tty)`
** Execute `source ~/.bashrc` in the terminal you will use to run the release script (`source ~/.zshrc` for MacOS)
* Clone your fork of LRA and then add a `remote` reference to `git@github.com:jbosstm/lra.git` by executing `git remote add upstream git@github.com:jbosstm/lra.git`
** When using an existing repository, run the following command:
+
[source,sh]
----
git fetch upstream; git reset --hard upstream/main
----
* The `narayana-release-process.sh` script requires the existence of the directory `~/tmp` (use `mkdir -p $HOME/tmp` before running the script)
+
WARNING: Ensure you do not have or need `~/tmp` before executing the release process as the release process uses that directory for its own purpose (remove `~/tmp` before running the script)

=== Execute the release script

Go to the directory where the Narayana repository is and run the script:

[source,sh]
----
# cd $PWD/narayana-release
./narayana-release-process.sh 1.0.2.Final 1.0.3.Final-SNAPSHOT jbosstm
----

* `1.0.2.Final` is the release to be done (most likely the version declared in the `pom.xml` file without `SNAPSHOT`, e.g. `1.0.2.Final-SNAPSHOT`)
* The new version will be used to update all `pom.xml` files in the code base, e.g. `1.0.3.Final-SNAPSHOT`

=== Post release actions

* Create a new release version in the https://github.com/jbosstm/lra/releases/new[GitHub repository]
** Select the tag just created
** The `Release title` should be the same version used for the tag just created (e.g. `1.0.2.Final`)
** It is possible to generate `Release notes` by selecting the previous tag and then let GitHub generate the text for you
** Set as latest release should be selected, if applicable
* Once the new LRA release has been created, create a new https://issues.redhat.com[WildFly issue] to update the version of LRA in WildFly
** Past examples can be query:
+
[source,sh]
----
project = WFLY AND text~"Update to Narayana LRA" ORDER BY created DESC
----
** Select the 'Fix Version/s' and Priority (if appropriate).
** Link it as "blocks" to any open WFLY issues that are resolved/alleviated with the new LRA release
** Open PR for WildFly, when possible it is recommended to create a branch (with the name of the WFLY issue) from the jboss-as project (https://github.com/jbosstm/jboss-as) and open the PR against wildfly main. This is a more open and collaborative way as more than one collaborator can work on the PR.
** Add a description to Wildfly issue (e.g. https://issues.redhat.com/browse/WFLY-20690[WFLY-20690]), for example the release link from GitHub
* A PR for Quarkus is automatically opened by the dependabot (checking the PR is good)

* Check that the artifacts that have been deployed to Maven central
* Email jbossts-announce@lists.jboss.org modifying this text:
+
[source,sh]
----
subject:LRA <VERSION>.Final is released

Hello,

The Narayana team are proud to announce the release of version <VERSION>.Final of LRA!

The maven artifacts for the release are available at maven central.

<< (Optional) Description of the main achievements of this release >>

Release: https://github.com/jbosstm/lra/releases/tag/<VERSION>.Final
Diff: https://github.com/jbosstm/lra/compare/<PREVIOUS_VERSION>.Final...<VERSION>.Final

Happy coding,
The Narayana team
----
** NOTE: If you don't immediately see the message in the archive, it is very likely that it needs to be approved
* Send the same message to Narayana google group to inform the community that a new version of LRA was released
* Announce that ‘LRA x.x.x.Final` is available on Zulip
* Consider publishing a tweet at https://twitter.com/narayana_io/[narayana_io] like: _"Narayana https://lists.jboss.org/archives/list/jbossts-announce@lists.jboss.org/thread/6H4I5KPSPIW7LGGLPVS7K2D4D74Q74UH/ released - find out more at https://lists.jboss.org/archives/list/jbossts-announce@lists.jboss.org/thread/6H4I5KPSPIW7LGGLPVS7K2D4D74Q74UH/ #narayanaio"_