How to deploy the artifact to the Maven-Central

See: [Upload to Maven-Central](https://blog.idrsolutions.com/2015/06/how-to-upload-your-java-artifact-to-maven-central/)

### GPG-settings

First you have t create a new key with **gpg**. If you do not have gpg installed on your system you have to install it.
For Ubuntu do following command will install **gpg**

`sudo apt-get install gpg`

Secondly you have to generate a new key. The following command will generate a new key.

`gpg --gen-key`

When you have generated the key and entered the passphrase you have to upload the key to a keyserver.

First list the available keys:

`gpg --list-secret-keys`

```
/home/sido/.gnupg/secring.gpg
-----------------------------
sec   2048R/3CD9B9B3 2017-06-08
uid                  Sido Haakma (semver-maven-plugin) <sido@haakma.org>
ssb   2048R/F5E3FD49 2017-06-08
```
Then set the keyserver you want to send the public key to:

`gpg --keyserver #keyserver#`

Finnaly you have to send the keys to the public key server:

` gpg --send-keys 3CD9B9B3`


### MAVEN-settings

The MAVEN-settings are as followed. You have to add the content below to your **settings.xml**. The paraphrase has to match the phrase you entered when you generated your key with **gpg --gen-key**.

```
<profile>
    <id>sign</id>
    activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
        <gpg.passphrase>password</gpg.passphrase>
    </properties> 
</profile>
```

You have to make the credentials to sonatype repository avaiable for the build. So have to add the following xml content to your **settings.xml**

```
<servers>
    <server>
        <id>ossrh</id>
        <username>your_username</username>
        <password>your_password</password>
    </server>
</servers>
```

Then you can deploy the artifact with MAVEN. Execute the following command.

`mvn clean deploy`