# Adding the plugin to your pom.xml

Include the following dependency in your pom.xml

```
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>semver-maven-plugin</artifactId>
  <version>3.0.0</version>
</plugin>
```

# Run configurations

You have to specify the configuration-tag to set the RUN_MODE.
 
```
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>semver-maven-plugin</artifactId>
  <version>3.0.0</version>
  <configuration>
    <runMode>RELEASE</runMode>
  </configuration>
</plugin>
```

The goals that use the **maven-release-plugin** are attached to RUN_MODES:

* RELEASE
* RELEASE_BRANCH
* RELEASE_BRANCH_RPM

It generates the `release.properties` and then the *release:prepare*-goal can be used to make the maven release-artifact.

The goals that are **native** are attached to RUNMODES:

* NATIVE
* NATIVE_BRANCH
* NATIVE_BRANCH_RPM
  
The **native**-method is developed in version: *3.0.0* to get rid of the dependency on the **maven-release-plugin**.
