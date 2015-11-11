# Releasing
This page is intended for WComponents framework developers with authority to build WComponents releases to Maven Central.

## Configuring the build machine - One time setup
You need to instal GPG and create a key pair. [Read this](http://central.sonatype.org/pages/working-with-pgp-signatures.html).

## Building
Three release goals are needed and you should ensure you activate the correct profile in your settings.xml. For example if your profile is `sonatype-oss-release`.

`mvn release:clean release:prepare release:perform -Psonatype-oss-release`

