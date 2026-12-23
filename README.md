# Ignition Maven Plugin

[![Maven Central](https://img.shields.io/maven-central/v/com.inductiveautomation.ignitionsdk/ignition-maven-plugin.svg)](https://central.sonatype.com/artifact/com.inductiveautomation.ignitionsdk/ignition-maven-plugin)

This is the maven plugin used in the Ignition SDK examples to build Ignition Modules.

# Build and Install

Check out the repo, and execute `mvn clean install`

Building or using the plugin requires Java 17 or later.


# Upgrading to 1.3.0

Version 1.3.0 targets Ignition 8.3 and later.

## Java 17

Maven must run on Java 17 or later. This doesn't limit the Java version your module's code targets.

## Removed `post` goal

Version 1.3.0 removes the `post` goal, which uploaded a module to a running gateway during the `install` phase. It relied
on module hot loading, which Ignition 8.3 and later don't support.

If your build fails with `Could not find goal 'post'`, remove `<goal>post</goal>` and any `<gatewayAddress>` setting from
the plugin's configuration in your `pom.xml`. To keep using hot loading with Ignition 8.1, stay on version 1.2.x.

## Removed parameters

The deprecated `skipClientCompression` and `packPropsFilename` parameters had no effect and are gone. Remove them from the
plugin's configuration.


# Releasing

Publishing a GitHub release runs the "Maven Release" workflow, which signs the artifacts and publishes them to Maven
Central. Published versions can't be changed or removed.

1. Create a `release/x.y.z` branch from `master`.
2. Set the version with `mvn versions:set -DnewVersion=x.y.z -DgenerateBackupPoms=false`, then commit and push.
3. Draft a GitHub release that targets the release branch, with the tag `vx.y.z`. Review the notes, then publish it.
4. After the workflow succeeds, set the next `-SNAPSHOT` version on the release branch and open a PR to merge it into
   `master`.

The workflow refuses to publish a SNAPSHOT version, or a version that doesn't match the tag.


# Project Scopes

Map each project in your build to the Ignition scopes it belongs to with `<projectScopes>`. `<scope>` combines the letters
`G` (gateway), `C` (client), and `D` (designer).

```xml
<projectScopes>
    <projectScope>
        <name>my-module-gateway</name>
        <scope>G</scope>
    </projectScope>
    <projectScope>
        <name>my-module-common</name>
        <scope>GCD</scope>
    </projectScope>
</projectScopes>
```

`<name>` matches the project's `<name>`. If no project has that name, it matches the `<artifactId>` instead. The plugin
logs a warning for an entry that matches neither.


# Module Dependencies

Declare the Ignition modules your module depends on with `<depends>` entries in the plugin's `<configuration>`.
Set `<required>true</required>` to mark a dependency as required; this writes `required="true"` on the
`<depends>` element in the generated module.xml. Leave it out (or set it to `false`) for a non-required dependency.

```xml
<depends>
    <depend>
        <scope>G</scope>
        <moduleId>com.inductiveautomation.vision</moduleId>
        <required>true</required>
    </depend>
</depends>
```

This produces the following in module.xml:

```xml
<depends scope="G" required="true">com.inductiveautomation.vision</depends>
```
