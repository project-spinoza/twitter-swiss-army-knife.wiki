
### Usage Patterns

1. The primary use of this tool is to retrieve information from Twitter's REST API
2. The tool's usage should be trough a command line facility
3. Twitter credentials should be specifiable through command line options or through environment variables
4. The tool should honor Twitter API Limits
5. The user should be able to specify custom rate limits

### Third Party Libraries

For Command Line We'll use the [JCommander Project](http://jcommander.org/)

For Low Level Interface to Twitter we'll use the [Twitter4J Project](http://twitter4j.org/en/index.html)

For JSON we'll use the relatively simple [org.json project](http://www.json.org/java/)

For Activity Streams we'll use the reference implementation in Java [Activity Streams 2.0 Reference Implementation](https://github.com/OpenSocial/activitystreams)

For logging we'll use [Log4j2](https://github.com/logentries/le_java/wiki/Log4j2)

### Coding and Construction Guidelines

1. We'll use a very simple architecture
2. When we can we'll avoid using complex design patterns or class hierarchies
4. When we can we'll also avoid dependency injection and other complex Java componentry
5. If we can we'll construct this as one big loop

### Architecture Layering

1. Main.java will be the top level driver class
2. CLIHandler.java will contain all the Command Line Logic

