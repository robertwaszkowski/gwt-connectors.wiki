Read the [Sonatype Guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide) first.

### Publishing Snapshots
To publish snapshot, run:
```
mvn clean deploy
```

### Publishing Releases
To prepare release, run:
```
mvn release:clean
mvn release:prepare
```

Then stage the release:
```
mvn release:perform
```