# semver-maven-plugin

The semver-maven-plugin is used to determine the next version of a MAVEN project. Symantic versioning is used to specify the version symantics.

Check: [semver.org](https://www.semver.org) for more information




## Build

To build the semver-maven-plugin, execute the following command:

`mvn clean package gpg:sign -Dgpg.passphrase=#passphrase#`