##Notes
- I did a lot of copy-pasting here, so if something looks incorrect or doesn't work, shoot me a message and I'll look into it and correct it
- The API interprets dates from strings in the format `2015-01-01T00:00:00.000Z` for notifications, and `2015-01-01 00:00:00` for everything else (as opposed to UTC epoch time or something) unless otherwise specified
- An * indicates a `nullable` or optional value of a model object.
- The iOS `User-Agent` is `Yik Yak/2.10.3 (iPhone; iOS 9.X.X; Scale/X.00)` where the `Scale` is either 2 or 3, and the version is your iOS version.
- attow stands for "at the time of writing"
- Every request takes the `User-Agent` and `Cookie` HTTP headers.
- I will refer to the following request parameters as "`general parameters`" since they're used so often
    - `userID`
    - `lat`
    - `long`
    - `userLat`
    - `userLong`
    - `version`
    - `horizontalAccuracy`
    - `verticalAccuracy`
    - `altitude`
    - `floorLevel`
    - `speed`
    - `course`
    - `salt`
    - `hash`

#**Table of Contents**

- [Base URLs](https://github.com/ThePantsThief/YakKit/wiki#base-urls)
- [Common parameters](https://github.com/ThePantsThief/YakKit/wiki#common-parameters))
- [Data Model](https://github.com/ThePantsThief/YakKit/wiki#data-model)
  - [Yak](https://github.com/ThePantsThief/YakKit/wiki#yak)
  - [Comment](https://github.com/ThePantsThief/YakKit/wiki#comment)
  - [Notification](https://github.com/ThePantsThief/YakKit/wiki#notification)
  - [PeekLocation](https://github.com/ThePantsThief/YakKit/wiki#peeklocation)
  - [ThreatCheck](https://github.com/ThePantsThief/YakKit/wiki#threatcheck)
- [Endpoints](https://github.com/ThePantsThief/YakKit/wiki#endpoints)
  - [Getting yak feeds](https://github.com/ThePantsThief/YakKit/wiki#getting-yak-feeds)
  - [Getting comments](https://github.com/ThePantsThief/YakKit/wiki#getting-comments)
  - [Getting user data](https://github.com/ThePantsThief/YakKit/wiki#getting-user-data)
  - [Posting](https://github.com/ThePantsThief/YakKit/wiki#posting)
  - [Commenting](https://github.com/ThePantsThief/YakKit/wiki#commenting)
  - [Voting](https://github.com/ThePantsThief/YakKit/wiki#voting)
  - [Misc](https://github.com/ThePantsThief/YakKit/wiki#misc)

---

#**Base URLs**

- `notify.yikyakapi.net`: notification related stuff
- `content.yikyakapi.net`
- `[region].yikyakapi.net`
  - Known regions:
    - `us-east-api`
    - `us-central-api`

#**Common parameters**
- `latitude`: the latitude of a coordinate
- `longitude`: the longitude of a coordinate
- `userID`: an alpha-numeric string in the form `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`

#**Data model**

###Yak
- `canUpvote`
- `canDownvote`
- `canReply`
- `comments`: comment count
- `deliveryID`: a number
- `gmt`: a timestamp, ie `1446841886.6224`
- *`handle`: usually `null`
- `hidePin`: usually `1`
- *`imageHeight`: an int
- *`imageWidth`: an int
- `latitude`
- `longitude`
- `liked`: how you voted on the yak (`-1`, `0`, `1`)
- *`location`: a dictionary with a `location` key
- `locationDisplayStyle`: `1` or `0`, usually `0`; I think `1` makes the blue pin appear
- `locationName`: ie `Houston`
- `message`: the yak's title
- `messageID`: ie `R/563febafd5867ebaec12c90ab`
- `numberOfLikes`: the yak's total score
- `score`: the yak's score, as a floating point number
- `posterID`: a short alphanumeric string
- `readOnly`
- `reyaked`
- *`thumbnailUrl`: the media's thumbnail URL
- `time`: probably the creation date, as a string
- `type`: `0` (no media), `6` (has media)
- *`url`: the media URL

###Comment
- `backID`: the identifier of the background color of the comment. `000` = OP
- `overlayID`: the identifier of the icon of the comment. `000` = OP
- `comment`: the body of the comment
- `commentID`: ie `R/563febafd5867ebaec12c90ab`
- `deliveryID`: a number
- `gmt`: an Epoch time stamp
- `liked`: how you voted on the comment (`-1`, `0`, `1`)
- `messageID`: the parent yak's `messageID`
- `numberOfLikes`: the comment's total score
- `posterID`
- `textStyle`: `"OP"`
- `time`: the comment's created date as a string

###Notification
- `__v`: undocumented, usually `0`
- `_id`: a hex string identifying the notification
- `body`: a string summarizing the notification, ie `"Someone replied to your Yak: \"This is my yak\" with \"Some reply\""
- `content`: ie `"\"This is my yak\" with \"Some reply\""
- `count`: undocumented, usually `0`
- `created`: self explanatory
- `hash_key`
- `key`
- `priority`: `normal`, other values unknown
- `reason`: `comment` or `vote`
- *`replyId`: `null` or an identifier
- `status`: `read` or `unread`
- `subject`: `Someone replied to your yak` or `X people have voted on your yak`
- `thingID`
- `thingType`: `comment` or `yak`, which is for posts
- `updated`: self explanatory
- `userID`: unsure if this is your own I'd or not, because they're all the same. Might be the ID of OP

###PeekLocation
- `canReply`
- `canReport`
- `canSubmit`
- `canVote`
- `delta`: a floating point number
- `inactive`
- `isFictional`
- `isLocal`
- `latitude`
- `longitude`
- `location`: also the title of the Peek cell
- `peedID`: a numeric string
- `photosEnabled`: whether the feed allows submitting media

###ThreatCheck
- `allowContinue`: `1` or `0`
- `message`
- `expression`: an array of regular expression strings

#**Endpoints**

###Getting yak feeds

- `https://[region].yikyakapi.net/api/getMessages`
  - Purpose: fetches the locations for the "peek" tab, the yak feed, and other misc info.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `bcEligible`
    - `bcEnabled`
    - `bcLat`
    - `bcLong`
    - `bcName`: ie `"Current Location"`
    - `featuredLocations`: an array of `PeekLocation` objects
    - `forceVerification`
    - `isVerified`
    - `messages`: an array of `Yak` objects
    - `otherLocations`: `[]` attow
    - `photosEnabled`: `1` or `0`
    - `yakarma`

- `https://[region].yikyakapi.net/api/hot`
  - Purpose: fetches the yak feed.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `messages`: an array of `Yak` objects, sorted by "hot"

- `https://[region].yikyakapi.net/api/getPeekMessages`
  - Purpose: fetches the feed for a peeked area.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `peekID`
    - general parameters
  - Response:
    - `messages`: an array of `Yak` objects

- `https://[region].yikyakapi.net/api/getAreaTops`
  - Purpose: fetches the top yaks in the given area.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `messages`: an array of `Yak` objects

###Getting comments

- `https://[region].yikyakapi.net/api/getComments`
  - Purpose: get yaks the user has recently commented on.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `messageID`
    - general parameters
  - Response:
    - `comments`: an array of `Comment` objects

###Getting user data

- `https://[retion].yikyakapi.net/api/getAllForUser/[userID]`
  - Purpose: retrieves the notifications for the given user.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `data`: an array of `Notification` objects
    - `error`: `{}`
    - `status`: `ok`, unknown

- `https://[retion].yikyakapi.net/api/getMyRecentYaks`
  - Purpose: get the user's recent yaks.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `messages`: an array of `Yak` objects

- `https://[retion].yikyakapi.net/api/getMyTops`
  - Purpose: get the user's top yaks.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `messages`: an array of `Yak` objects

- `https://[retion].yikyakapi.net/api/getMyRecentReplies`
  - Purpose: get yaks the user has recently commented on.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - Response:
    - `messages`: an array of `Yak` objects



###Posting

- `https://[region].yikyakapi.net/api/sendMessage`
  - Purpose: posts a yak.
  - Type: `POST`
  - Headers: `Cookie`
  - Parameters:
    - general parameters
  - URLEncoded parameters:
    - `hidePin`: `1` or `0`, `1` attow
    - `lat`
    - `long`
    - `message`: the yak's title
    - `userID`
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/deleteMessage`
  - Purpose: posts a yak.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `messageID`
    - general parameters
  - Response: ?

###Commenting

- `https://[region].yikyakapi.net/api/postComment`
  - Purpose: posts a yak.
  - Type: `POST`
  - Headers: `Cookie`
  - Parameters:
    - general parameters
  - URLEncoded parameters:
    - `comment`: the body of the comment to post
    - `messageID`: the `messageID` of the yak to comment on
    - `userID`
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/deleteComment`
  - Purpose: posts a yak.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `commentID`
    - general parameters
  - Response: ?

###Voting

- `https://[region].yikyakapi.net/api/likeMessage`
  - Purpose: upvotes or clears the upvote of a yak.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `messageID`
    - general parameters
  - Response: ?

- `https://[region].yikyakapi.net/api/downvoteMessage`
  - Purpose: downvotes or clears the downvote of a yak.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `messageID`
    - general parameters
  - Response: ?

- `https://[region].yikyakapi.net/api/likeComment`
  - Purpose: upvotes or clears the upvote of a comment.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `commentID`
    - general parameters
  - Response: ?
  
- `https://[region].yikyakapi.net/api/downvoteComment`
  - Purpose: downvotes or clears the downvote of a comment.
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `commentID`
    - general parameters
  - Response: ?

###Misc

- `https://[region].yikyakapi.net/api/logEvent`
  - Purpose: probably used internally to log events like "application opened" etc.
  - Type: `POST`
  - Headers: `Cookie`
  - Parameters: `eventType`, `userID`
  - Response: `1` or `0`

- `https://content.yikyakapi.net/api/refreshers/locate`
  - Purpose: unknown
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: `latitude`, `longitude` 
  - Response: `{}`

- `https://notify.yikyakapi.net/api/updateBatch`
  - Purpose: unknown
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: general parameters
  - URLEncoded parameters:
    - `notificationIDs[]`
    - `status`: ie `unread`
    - `userID`
  - Response:
    - `data`: not present attow but I'm betting it's here. ~~an array of `Notification` objects~~
    - `error`: `{}`
    - `status`: `ok`, unknown

- `https://content.yikyakapi.net/api/configurations/locate`
  - Purpose: retrieves configuration settings for the app.
  - Note: returns `304` if nothing is new
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: (all self explanatory)
    - `lat`
    - `lng`
    - `yakkerID`
  - Response:
    - `configuration`
      - `basecamp`
        - `tutorialUrl`
      - `drafts`
        - `enabled`: t/f
      - `endpointUrl`: ie `https://us-central-api.yikyakapi.net/api`, appears to be used for voting but not for fetching the feed
      - `googleAnalytics`: not worth documenting imo
      - `rating`
        - `ratingRetryInterval`
        - `ratingThreshold`
        - `shouldPromptForRating`: t/f
      - `ratingThreshold`
        - `ratingRetryInterval`
        - `ratingThreshold`
      - `shareThreshold`
        - `famousThreshold`: `20` attow
        - `message`
        - `shareThreshold`: `3` attow
        - `title`
      - `threatChecks`: an array of `ThreatCheck` objects
      - `verification`
        - `voiceVerificationLevel`: `1` attow
        - `whitelistedCountriesForVoice`: an array of dictionaries with the keys `country_code` and `country_name`
      - `voting`
        - `enableVoteChanging`: t/f
        - `yakarmaIncreaseValue`: `1` attow
      - `webAuthentication`
        - `endpointUrl`: `https://beta.yikyak.com` attow
        - `minimumThreshold: `5000` attow
      - `yikYakRepApplicationConfiguration`
        - `applicationUrl`: `http://goo.gl/forms/jgjkAodnqy` attow
        - `entryText`: `Apply to Be a Yik Yak Campus Rep` attow
        - `yakarmaThreshold` `30000` attow
    - `hash`: a hash string