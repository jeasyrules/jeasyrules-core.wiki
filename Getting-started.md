# Table of content

* [Table of content](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#table-of-content)
* [Installation with maven](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#installation-with-maven)
    + [Maven repository](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#maven-repository)
    + [Maven dependency](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#maven-dependency)

# Installation with maven

## Maven repository

```xml
<repository>
    <id>jeasyrules-mvn-repo</id>
    <url>https://raw.github.com/jeasyrules/jeasyrules-core/mvn-repo/</url>
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
    </snapshots>
</repository>
```

## Maven dependency

```xml
<dependency>
    <groupId>jeasyrules</groupId>
    <artifactId>jeasyrules-core</artifactId>
    <version>${jeasyrules-core.version}</version>
</dependency>
```