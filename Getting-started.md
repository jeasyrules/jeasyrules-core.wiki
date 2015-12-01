# Table of content

* [Table of content](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#table-of-content)
* [Installation with maven](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#installation-with-maven)
    + [Maven repository](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#maven-repository)
    + [Maven dependency](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#maven-dependency)
* [How to use](https://github.com/jeasyrules/jeasyrules-core/wiki/Getting-started#how-to-use)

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

# How to use

A CSV file can contains 3 types of columns:
* The predicates (which begins with P_) with 3 possible values:
    + 1 : true
    + 0 : false
    + empty: to ignore
* The decisions (which begins with D_) : returned values from a set of predicates
* The validation rules (which begins with V_) : rules which take a value object and ruleStorage as parameter and which return true or false