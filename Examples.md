Base Configuration
------------------

For most applications, the following configuration works well as a starting point.
```
rules:
  - pattern:
      - 'com\\.sun\\.management:type=HotSpotDiagnostic:DiagnosticOptions'
      - 'java\\.lang:type=Threading:AllThreadIds'
    skip: true
  - pattern: 'java.lang'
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