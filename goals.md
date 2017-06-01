The goals that can be executed are listed below:

* **patch**

    Create a bug-fix on your project: 0.0.x. 

* **minor**

    Create a non-breaking new feature on your project: 0.x.0.

* **major**

    Create a breaking changes in your project: x.0.0.

* **rollback**

    Rollback a patch, minor or major version. Also deletes created GIT-tags on local and remote repository.


* **cleanup-git-tags**

    `@Deprecated`
    
    Cleanup remote and local **build-**tags. Run before the build-server makes a release.

## Run the goals

The goals that use the **maven-release-plugin** are attached to RUNMODES:

* RELEASE
* RELEASE_BRANCH
* RELEASE_BRANCH_RPM

To run the goals please execute the following commands:

* `mvn semver:patch release:prepare`
* `mvn semver:minor release:prepare`
* `mvn semver:major release:prepare`

The goals that are **native** are attached to RUNMODES:

* NATIVE
* NATIVE_BRANCH
* NATIVE_BRANCH_RPM

To run the goals please execute the following commands:

* `mvn semver:patch`
* `mvn semver:minor`
* `mvn semver:major`
* `mvn semver:rollback` 