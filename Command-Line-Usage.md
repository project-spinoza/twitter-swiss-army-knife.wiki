command line usage of tsak

## dumpFollowerIDs
This command dumps twitter user's followers IDs to the given output file. The number of followers are subjected to Twitter rate limits.
### Options
* `-uname`<br>
twitter user screen name<br>

* `-uid`<br>
twitter user id<br>

* `-o`<br>
optional output file name to which follower IDs will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpFollowerIDs -uname screen_name -limit 1 -o followerIDs.txt`<br>OR<br>
`tsak dumpFollowerIDs -uid 101010111 -limit 1 -o followerIDs.txt`
<br>
<br>
