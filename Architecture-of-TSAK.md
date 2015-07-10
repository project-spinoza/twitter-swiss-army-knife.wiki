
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