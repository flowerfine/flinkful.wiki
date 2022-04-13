# Quick Start

add `<repository>` and `<dependency>` to `pom.xml`:

```xml
<repositories>
    <repository>
        <id>central</id>
        <name>Central</name>
        <url>https://repo1.maven.org/maven2/</url>
    </repository>
</repositories>
<dependency>
    <groupId>cn.sliew</groupId>
    <artifactId>flinkful-cli-descriptor</artifactId>
    <version>${flinkful.version}</version>
</dependency>
<dependency>
    <groupId>cn.sliew</groupId>
    <artifactId>flinkful-cli-frontend</artifactId>
    <version>${flinkful.version}</version>
</dependency>
```

