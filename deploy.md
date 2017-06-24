How to deploy the artifact to the OSS Sonatype Opensource Repository.

This repository will be synced with the Maven Central every 2 hours if your artifact has been validated by Sonatype.

See: [Upload to Maven-Central](https://blog.idrsolutions.com/2015/06/how-to-upload-your-java-artifact-to-maven-central/)

### GPG-settings

First you have t create a new key with **gpg**. If you do not have gpg installed on your system you have to install it.
For Ubuntu do following command will install **gpg**

`sudo apt-get install gpg`

Secondly you have to generate a new key. The following command will generate a new key.

`gpg2 --gen-key`

#### Upload keys to keyserver

When you have generated the key and entered the passphrase you have to upload the key to a keyserver.

First list the available keys:

`gpg2 --list-secret-keys`

```
#homedir#/.gnupg/secring.gpg
-----------------------------
sec   2048R/#public_key_id# 2017-06-08
uid                  #Name# #description# #email#
ssb   2048R/#private_key_id# 2017-06-08
```
Then set the keyserver you want to send the public key to:

`gpg2 --keyserver #keyserver# --send-keys #public_key_id#` 

For example:

`gpg2 --keyserver hkp://pool.sks-keyservers.net --send-key 3CD9B9B3`

**Troubleshooting**

Sometimes the port to the keyserver isn't open. Please open de port in the firewall; execute (in Ubuntu):

`ufw allow 11371`

### Jenkins GPG configuration

When you use a Jenkins-docker you have to export the keys to 2 key-files:

* `gpg2 --export #name@domain.ext# > #name-of-key#-public.key`
* `gpg2 --export-secret-key #name@domain.ext# > #name-of-key#-private.key`

Then when you exported the keys you have to import them when the docker-container is running. Execute the commandś below:

* `gpg2 --import loopback ~/.m2/#name-of-key#-public.key`
* `gpg2 --import --pinentry-mode loopback ~/.m2/#name-of-key#-private.key`

Finally you have te set you gpg-confoguration on disk right. In de #user-homedir#/.gnupg/ there have to be 2 files with the following content:

* gpg.conf --> pinentry-mode loopback
* gpg-agent.conf --> allow-loopback-pinentry

### MAVEN-settings

The MAVEN-settings are as followed. You have to add the content below to your **settings.xml**. The paraphrase has to match the phrase you entered when you generated your key with **gpg --gen-key**.

You have to make the credentials to sonatype repository available for the build. So have to add the following xml content to your **settings.xml**

```
<servers>
    <server>
        <id>gpg.passphrase</id>
        <passphrase>#gpg-passphrase#</passphrase>
    </server>
    <server>
        <id>ossrh</id>
        <username>#your_sonatype_username#</username>
        <password>#your_sonatype_password#</password>
    </server>
</servers>
```

Then you can deploy the artifact with MAVEN. Execute the following command.

`mvn clean deploy`