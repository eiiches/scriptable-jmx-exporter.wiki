Base Configuration
------------------

For most applications, the following configuration works well as a starting point.
```
rules:
  - pattern:
      - 'com\\.sun\\.management:type=HotSpotDiagnostic:DiagnosticOptions'
      - 'java\\.lang:type=Threading:AllThreadIds'
    skip: true
  - pattern: 'java.lang|java.nio'
    transform: default_transform_v1(["type"]; false)
```

Examples
--------

### Apache Flume

[Base Configuration](#base-configuration) is probably enough. If you have many (>100) sink instances, you might want to omit some sink metrics.

```
  - pattern: 'org\\.apache\\.flume\\.sink:type=foo-sink.*'
    skip: true
```

### [eiiches/java-procfs-mbeans-agent](https://github.com/eiiches/java-procfs-mbeans-agent)

[Base Configuration](#base-configuration) is probably enough. If you want metric names to contain the path to the metric file in /proc filesystem (which is a `path` key property of the MBeans), you can do so using the following rule.

```
  - pattern: 'procfs'
    transform: default_transform_v1(["path"]; false)
```
