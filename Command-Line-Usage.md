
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

## dumpAccountSettings 
Based on provided credentials, this command will dump all of the account properties and settings of the authenticating user to the output file.
### Options
* `-o`<br>
Name of the output file to which the result will be dumped.<br>


#### Usage
`tsak dumpAccountSettings -o accountSettings.txt`
<br>
<br>


## dumpFriendIDs 
This command dumps a valid twitter user's friends IDs to the given output file. The number of friends IDs are subjected to Twitter rate limits.
### Options
* `-uname`<br>
twitter user screen name<br>

* `-uid`<br>
twitter user id<br>

* `-o`<br>
optional output file name to which friends IDs will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpFriendIDs -uname ScreenName -limit 1 -o friendsIDs.txt`<br>OR<br>
`tsak dumpFriendIDs -uid 01010101 -limit 1 -o friendsIDs.txt`
<br>
<br>


## dumpUserTimeLine 
This command dumps a twitter user's statuses to a file. The number of dumped Tweets are subjected to Twitter rate limits and cannot exceeds 2700/15min.
### Options
* `-uname`<br>
twitter user screen name<br>

* `-uid`<br>
twitter user id<br>

* `-o`<br>
optional output file name to which userTimeLine will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpUserTimeLine -uname ScreenName -limit 1 -o userTimeLine.txt`<br>OR<br>
`tsak dumpUserTimeLine -uid 101010111 -limit 1 -o userTimeLine.txt`
<br>
<br>

## dumpHomeTimeLine 
This command dumps Home TimeLine (Based on provided Twitter Keys and access token) to the provided output file. The number of dumped Tweets are subjected to Twitter rate limits.
### Options
* `-o`<br>
Name of the output file to which Home timeline will be dumped..<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpHomeTimeLine -o output.txt`

<br>
<br>
## dumpTweets 
This command dumps searched Tweets containing the provided keywords to the given output file. The number of retrieved Tweets are subjected to Twitter rate limits.
### Options
* `-keywords`<br>
Search tweets containing these keywords<br>
* `-o`<br>
Name of the output file to which the searched Tweets will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpTweets -keywords "KEY words" -limit 1 -o output.txt`
<br>
<br>

## dumpOwnRetweets 
Based on provided credentials, this command dumps retweets of authenticated user to provided output file. The number of dumped retweets are subjected to Twitter rate limits and cannot exceeds 1500/15min.
### Options
* `-o`<br>
Name of the output file to which own Tweets will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpOwnRetweets -o OwnRetweets.txt`
<br>
<br>

## dumpStatus 
This command dumps a twitter Status to the given output file as per provided status-id.
### Options
* `-sid`<br>
Status ID of the desired status.<br>
* `-o`<br>
Name of the output file to which the Twitter status will be dumped..<br>

#### Usage
`tsak dumpStatus -sid 01010101 -o Statuses.txt`
<br>
<br>

## dumpRetweeters 
This command dumps retweeters of the specified Tweet to the given output file, as per provided status-id. The number of dumped retweeters are subjected to Twitter rate limits.
### Options
* `-sid`<br>
Status ID of the desired status.<br>
* `-o`<br>
Name of the output file to which the Retweeters of the Specified Tweet will be dumped.<br>

#### Usage
`tsak dumpRetweeters -sid 01010101 -o Retweeters.txt`
<br>
<br>

## dumpMentionsTimeLine 
This command dumps the tweets (containing a users’s @screen_name) for the authenticating user. The number of retrieved tweets are subjected to Twitter rate limits.
### Options


* `-o`<br>
Name of the output file to which the Mention timeline of authenticated user, will be dumped.<br>


#### Usage
`tsak dumpMentionsTimeLine -o MentionTimeline.txt`
<br>
<br>


## dumpUsersLookup 
This command dumps the specified twitter users data whose twitter's ids/screen_name are given in the input file.
### Options
* `-i`<br>
Path/Name of the file in containing id's/screen_names of the users to be Looked up.<br>


* `-o`<br>
Name of the output file to which the required users will be dumped.<br>


#### Usage
`tsak dumpUsersLookup -i ids.txt -o lookup.txt`
<br>
<br>

## dumpBlockList 
This command dumps the blocked users list of twitter authenticated user to the provided output file. The number of blocked users retrieved are subjected to Twitter rate limits.
### Options

* `-o`<br>
Name of the output file to which list of blocked users will be dumped.<br>


#### Usage
`tsak dumpBlockList -o blocklists.txt`
<br>
<br>

## searchUsers 
This command dumps the twitter users to the given output file. whose names or screen names matches the keywords. The number of retrieved twitter users are subjected to Twitter rate limits.
### Options
* `-keywords`<br>
Key word/s that are the Name or ScreenName of the Twitter users.<br>


* `-o`<br>
Name of the output file to which the Result Users will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak searchUsers -keywords "Key Word" -o users.txt`
<br>
<br>

## showFriendShip 
This command dumps the relationship properties between the source user and target user, to the given ouput file. Either twitter screen names or IDs will be needed for both source and target user.
### Options
* `-suser`<br>
ScreenName or ID of the source user.<br>

* `-tuser`<br>
ScreenName or ID of the Target user.<br>

* `-o`<br>
Name of the output file to which the result relation will be dumped.<br>


#### Usage
`tsak showFriendShip -suser ScreenName -tuser ScreenName -o friendship.txt`
<br>
<br>


## dumpFriendsList 
This command dumps a collection of users that the specified user is following (also known as their “friends”). The number of friend are subjected to Twitter rate limits.
### Options
* `-uname`<br>
The screen_name of the user for whom to return results for.<br>

* `-uid`<br>
The ID of the user for whom to return results for.<br>

* `-o`<br>
Name of the output file to which the Result Users will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpFriendsList -uname screenname -limit 1 -o friendlist.txt`<br>OR<br>
`tsak dumpFriendsList -uid 01010101 -limit 1 -o friendlist.txt`
<br>
<br>

## dumpFollowersList 
This command dumps a collection of users that the specified user is followed by (otherwise known as their “followers”).
### Options
* `-uname`<br>
The screen_name of the user for whom to return results for.<br>

* `-uid`<br>
The ID of the user for whom to return results for.<br>

* `-o`<br>
Name of the output file to which the Result Users will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpFollowersList -uname screenname -limit 1 -o followers.txt`<br>OR<br>
`tsak dumpFollowersList -uid 010101 -limit 1 -o followers.txt`
<br>
<br>

## dumpFavourites 
This command dumps the favourite tweets of the authenticated user to the provided output file. The number of favourite tweets to be dumped, are subjected to Twitter rate limits.
### Options
* `-o`<br>
Name of the output file to which the Result Tweets will be dumped.<br>


#### Usage
`tsak dumpFavourites -o favourites.txt`
<br>
<br>

## dumpSugeestedUserCats 
This command dumps the list of suggested user categories. The number of retrieved suggested user categories are subjected to Twitter rate limits.
### Options


* `-o`<br>
Name of the output file to which the Result users will be dumped.<br>


#### Usage
`tsak dumpSugeestedUserCats -o catagories.txt`
<br>
<br>


## dumpUserSuggestions 
This command dumps the users in a specified twitter category to the given output file.
### Options
* `-o`<br>
Name of the output file to which the result users will be dumped.<br>


#### Usage
`tsak dumpUserSuggestions -slug family -o suggestions.txt`
<br>
<br>

## dumpMemberSuggestions 
This command dumps twitter users in a given category of the Twitter suggested user list and also their most recent status if they are not a protected user, to the given ouput file. The number of retrieved twitter users are subjected to Twitter rate limits.rate limits.
### Options
* `-slug`<br>
The short name of list or a category.<br>


* `-o`<br>
Name of the output file to which the result users will be dumped.<br>


#### Usage
`tsak dumpMemberSuggestions -slug family -o members.txt`
<br>
<br>

## dumpUserLists 
This command dumps all twitter lists in which the authenticated or specified user subscribes to, including their own. By default it retrieves the authenticated user subscribe list.
### Options
* `-uname`<br>
The screen_name of the user for whom to return results for.<br>

* `-uid`<br>
twitter user id<br>

* `-o`<br>
Name of the output file to which the Twitter lists will be dumped of the specified user.<br>


#### Usage
`tsak dumpUserLists -uname screenName -o lists.txt`<br>OR<br>
`tsak dumpUserLists -uid 010101 -o lists.txt`
<br>
<br>

## dumpListStatuses 
This command dumps tweets of the specified list authored by list members to the given output file. Retweets are included by default. The number of retrieved tweets are subjected to Twitter rate limits.
### Options
* `-lid`<br>
The ID of List for which statuses will be return.<br>

* `-o`<br>
Name of the output file to which the Result Statuses will be dumped.<br>


#### Usage
`tsak dumpListStatuses -lid 010101 -o liststatuses.txt`
<br>
<br>


## dumpSavedSearches 
This command dumps the authenticated user’s saved search queries to the given ouput file. The number of retrieved queries are subjected to Twitter rate limits.
### Options


* `-o`<br>
Name of the output file to which the result will be dumped.<br>


#### Usage
`tsak dumpSavedSearches -o searches.txt`
<br>
<br>

## lookupFriendShip 
This command the relationships of the authenticating user to the users contained in the given input file contained of 100 twitter screen names or IDs. Values for connections can be: following, following_requested, followed_by, none, blocking, muting.
### Options
* `-i`<br>
Path/Name of the file in containing id's/screen_names of the users to be looked up for frienship properties to authenticating user.<br>

* `-o`<br>
Name of the output file to which the required users will be dumped.<br>
#### Usage
`tsak lookupFriendShip -i ids.txt -o frndships.txt`
<br>
<br>

## dumpIncomingFriendships 
This command dumps a collection of numeric IDs of twitter users to the provided output file, who has a pending follow request to the authenticating user.
### Options
* `-o`<br>
Name of the output file to which the result will be dumped.<br>


* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpIncomingFriendships -limit 1 -o frndships.txt`
<br>
<br>

## dumpOutgoingFriendships 
This command dumps a collection of numeric IDs for every protected user for whom the authenticating twitter user has a pending follow request, to the given output file. The number of retrieved twitter IDs are subjected to Twitter rate limits.
### Options
* `-o`<br>
Name of the output file to which the result will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpOutgoingFriendships -limit 1 -o frndships.txt`
<br>
<br>

## dumpGeoDetails 
This command will dump all the information about the specified place, of which ID is provided.
### Options
* `-pid`<br>
Place ID, for which the geo details will be returned.<br>

* `-o`<br>
Name of the output file to which the result will be dumped.<br>
#### Usage
`tsak dumpGeoDetails -pid 00685eca27fbd26b -o ginfo.txt`
<br>
<br>

## dumpSimilarPlaces 
This command will dump all the similar place for the specified place, to the given output file. The number of retrieved places are subjected to Twitter rate limits.
### Options
* `-lat`<br>
Latitude of the place, for which the result will be returned.<br>

* `-long`<br>
Longitude of the place, for which the result will be returned.<br>
* `-pname`<br>
Name of the place, for which the result will be returned.
* `-o`<br>
Name of the output file to which the result will be dumped.<br>


#### Usage
`tsak dumpSimilarPlaces -lat 51.5072 -long 0.1275 -pname london -o places.txt`
<br>
<br>

## searchPlace 
This command will dump all the information about the required place, of which latitude and longitude are provided.
### Options
* `-lat`<br>
Latitude of the place, which is to be searched.<br>

* `-long`<br>
Longitude of the place, which is to be searched.<br>

* `-o`<br>
Name of the output file to which the result will be dumped.<br>


#### Usage
`tsak searchPlace -lat 51.5072 -long 0.1275 -o place.txt`
<br>
<br>

## dumpAvailableTrends 
This command dumps the locations for which Twitter has trending topic information, to provided output file.
### Options

* `-o`<br>
Name of the output file to which the result trends will be dumped.<br>

#### Usage
`tsak dumpAvailableTrends -o output.txt`
<br>
<br>

## dumpPlaceTrends 
This command dumps top 10 trending topics for the specific WOEID to the given output file, if trending information is available for it.
### Options
* `-woeid `<br>
The Yahoo! Where On Earth ID of the location.<br>

* `-o`<br>
Name of output file to which the trends will be dumped.<br>
#### Usage
`tsak dumpPlaceTrends -woeid 010101 -o trends.txt`
<br>
<br>

## dumpClosestTrends 
This command dumps locations for which the twitter has trending topic information that is closest to the specified location, to the provided output file.
### Options
* `-lat`<br>
Latitude of place (e.g 51.5072 for London).<br>

* `-long`<br>
Longitude of place (e.g -0.1275 for London).<br>

* `-o`<br>
Name of output file to which the result will be dumped.<br>


#### Usage
`tsak dumpClosestTrends -lat 0.0 -long 0.0 -o ClosestTrends.txt`
<br>
<br>

## dumpMutesIDs 
This command dumps an array of numeric user ids that are muted by the authenticating twitter user, to the given output file. The number of retrieved twitter IDs are subjected to Twitter rate limits.
### Options
* `-o`<br>
Name of the output file to which the IDs will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.<br>

#### Usage
`tsak dumpMutesIDs -limit 1 -o mutes.txt`
<br>
<br>
## dumpMutesList 
This command dumps all users that are muted by the authenticating twitter user to the given output file. The number of retrieved twitter users are subjected to Twitter rate limits.
### Options
* `-o`<br>
Name of the output file to which muted users will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.<br>

#### Usage
`tsak dumpMutesList -limit 1 -o mutes.txt`
<br>
<br>

## dumpUserListMemberships 
This command dumps all users that are muted by the authenticating twitter user to the given output file. The number of retrieved twitter users are subjected to Twitter rate limits.
### Options
* `-uname`<br>
Screen name of the user who has membership in twitter lists.<br>

* `-uid`<br>
Numeric ID of the user who has membership in twitter lists.<br>
* `-o`<br>
Name of the output file to which the twitter Lists will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.<br>

#### Usage
`tsak dumpUserListMemberships -uname screenName -limit 1 -o memberships.txt`<br>OR<br>
`tsak dumpUserListMemberships -uid 010101 -limit 1 -o memberships.txt`
<br>
<br>


## dumpUserListSubscribers 
This command dumps all subscribers of the specified list to the given output file. Private list subscribers will only be shown if the authenticated user owns the specified list. The number of retrieved twitter lists are subjected to Twitter rate limits.
### Options
* `-lid`<br>
Numerical twitter ID of a list.<br>
* `-o`<br>
Name of the given output file to which the List Subcribers will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpUserListSubscribers -lid 02020202 -limit 1 -o subscribers.txt`
<br>
<br>

## dumpUserListMembers 
This command dumps all members of specified twitter list to the given output file. Private list members will only be shown if the authenticated user owns the specified list. The number of retrieved list members are subjected to Twitter rate limits.
### Options
* `-lid`<br>
Numerical ID of a twitter list.<br>
* `-o`<br>
Name of the output file to which the List members will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpUserListMembers -lid 02020202 -limit 1 -o output.txt`
<br>
<br>

## dumpUserListSubscriptions 
This command dumps a collection of the lists to the given ouput file, in which the specified user is subscribed to. Other than user’s own lists. The number of retrieved twitter lists are subjected to Twitter rate limits.
### Options
* `-uname`<br>
Screen name of a valid twitter user.<br>
* `-o`<br>
Name of the output file to which the List Memebership users will be dumped.<br>

* `-limit`<br>
Represents API limits for the above command and it has a default value 1. This argument is optional.
#### Usage
`tsak dumpUserListSubscriptions -uname screenName -limit 1 -o subscription.txt`
<br>
<br>

## streamStatuses 
Based on provided credentials, this command will dump all the streaming tweets.
### Options
* `-keywords`<br>
comma separated list of keywords e.g. iphone OR iphone,samsung.<br>
* `-o`<br>
Name of the output file, optional parameter<br>

* `-show`<br>
use this option if you want the online streaming to be displayed on console.
#### Usage
`tsak streamStatuses -keywords "iPhone" -o streamsOut.txt`
<br>OR<br>
`tsak streamStatuses -keywords "iPhone" -show -o streamsOut.txt`
<br>
<br>

## Help 
use option --help with tsak command to display command options.
#### Usage
`tsak dumpFollowerIDs --help`
<br>
<br>