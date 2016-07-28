##Notes
I did a lot of copy-pasting here, so if something looks incorrect or doesn't work, shoot me a message and I'll look into it and correct it

- ***Query*** refers to the parameters sent within the URL itself; ***body parameters*** refer to the HTTP body itself and are sent as a URL encoded string unless otherwise specified.
- The API interprets dates from strings in the format **`2015-01-01T00:00:00.000Z`** for notifications, and **`2015-01-01 00:00:00`** for everything else (as opposed to UTC epoch time or something) unless otherwise specified
- An **asterisk (*)** indicates a **`nullable`** or optional value of a model object.
- The iOS `User-Agent` is **`Yik Yak/3.6 (iPhone; iOS X.X.X; Scale/X.00)`** where the `Scale` is either 2 or 3, and the version is your iOS version. The app appears to use the exact version shown in the App Store in the user agent.
- attow stands for "at the time of writing"
- Every request takes the `User-Agent` and `Cookie` HTTP headers.
- I will refer to the following request parameters as ***"general parameters"*** since they're used so often. 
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
    - `salt` (see [Request Signing](https://github.com/ThePantsThief/YakKit/wiki#request-signing))
    - `hash` (see [Request Signing](https://github.com/ThePantsThief/YakKit/wiki#request-signing))

#**Table of Contents**

- [Base URLs](https://github.com/ThePantsThief/YakKit/wiki#base-urls)
- [Common parameters](https://github.com/ThePantsThief/YakKit/wiki#common-parameters)
- [Request Signing](https://github.com/ThePantsThief/YakKit/wiki#request-signing)
- [Data Model](https://github.com/ThePantsThief/YakKit/wiki#data-model)
  - [Yak](https://github.com/ThePantsThief/YakKit/wiki#yak)
  - [Comment](https://github.com/ThePantsThief/YakKit/wiki#comment)
  - [Notification](https://github.com/ThePantsThief/YakKit/wiki#notification)
  - [PeekLocation](https://github.com/ThePantsThief/YakKit/wiki#peeklocation)
  - [ThreatCheck](https://github.com/ThePantsThief/YakKit/wiki#threatcheck)
- [Endpoints](https://github.com/ThePantsThief/YakKit/wiki#endpoints)
  - [Getting yak feeds](https://github.com/ThePantsThief/YakKit/wiki#getting-yak-feeds)
  - [Getting comments](https://github.com/ThePantsThief/YakKit/wiki#getting-comments)
  - [Getting information about a yak](https://github.com/ThePantsThief/YakKit/wiki#getting-information-about-a-yak)
  - [Getting user data](https://github.com/ThePantsThief/YakKit/wiki#getting-user-data)
  - [Authenticating for chat](https://github.com/ThePantsThief/YakKit/wiki#authenticating-for-chat)
  - [Posting](https://github.com/ThePantsThief/YakKit/wiki#posting)
  - [Commenting](https://github.com/ThePantsThief/YakKit/wiki#commenting)
  - [Voting](https://github.com/ThePantsThief/YakKit/wiki#voting)
  - [Registration](https://github.com/ThePantsThief/YakKit/wiki#registration)
  - [Profiles](https://github.com/ThePantsThief/YakKit/wiki#profiles)
  - [Misc](https://github.com/ThePantsThief/YakKit/wiki#misc)

---

#**Base URLs**

- `notify.yikyakapi.net`: notification related stuff
- `content.yikyakapi.net`
- `[region].yikyakapi.net`
  - Known regions:
    - `us-east-api`
    - `us-central-api`
    - `us-southeast-api`
    - `us-west-api`
    - `asia-api`
    - `europe-api`
  - See [getting region base URLs](https://github.com/ThePantsThief/YakKit/wiki/getting-region-base-urls)
- `signedup.yikyakapi.net/upload`: used to upload photos.
- `www.yikyak.com/api/auth/initPairing`: used to get a token for the web client

#**Common parameters**
- `latitude`: the latitude of a coordinate
- `longitude`: the longitude of a coordinate
- `userID`: an alpha-numeric string in the form `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`

#**Request signing**
Requests are made with all of the general parameters, two of which are computed at the time of the request: **`salt`** and **`hash`**. The **`salt`** is just a [**UNIX timestamp**](http://unixtimestamp.com/) which is the number of seconds since January 1st, 1970. (10 digits, be careful, as using milliseconds will make some requests return with `500`). The `hash` is computed from the URL for a given request (with all associated query parameters appended, minus `salt` and `hash` of course). Take that URL and throw out the host and scheme so that you're left with the endpoint and parameters, make sure to include the leading `/`. So if you have `https://us-east-api.yikyakapi.net/api/someEndpoint?foo=123&bar=abc`, the **hash input** would be **`/api/someEndpoint?foo=123&bar=abc`**

Take the **HMAC-SHA1** of what's left and convert it to a **base 64 encoded string**, and you have your `hash`. *Be sure to URL encode it before you add it to your query.*

Pseudocode:

```
url  = "https://us-east-api.yikyakapi.net/api/someEndpoint?foo=123&bar=abc"
salt = timestampString() // ie "1466195120"
hashInput = url.endpointAndParams() // ie "/api/someEndpoint?foo=123&bar=abc"
hashData  = hmacsha1(hashInput).base64EncodedString()
hash = hashData.URLEncodedString()
url += "&salt=" + salt " "&hash=" + hash
```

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
- `nickname`: the username of the poster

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
- `posterID`: short alpha-numeric string
- *`textStyle`: `"OP"`
- `time`: the comment's created date as a string
- `nickname`: the username of the poster

###Notification

- `__v`: undocumented, usually `0`
- `_id`: a hex string identifying the notification
- *`body`: a string summarizing the notification, usually `subject: + content`
- `content`: ie *"Some reply" to your yak "This is my yak"*
- `count`: undocumented, usually `0`
- `created`: self explanatory
- *`hash_key`: `userID:thingID:SomeoneElseRepliedToTheYak` for reply, `thingID:userID:vote:reply` for vote, `thingID_handleRemoved` for `handleRemoved` reason
- *`key`: `userID_thingID_comment` for reply, `thingID_vote` for vote, `thingID_handle_reset_` for `handleRemoved` reason
- *`navigationUrl`: ie `yikyak://peek/numbers` or `yikyak://handle/create`
- `priority`: `normal`, other values unknown
- *`reason`: `comment` or `vote` or `handleRemoved` or `fictional`
- *`replyId`: `null` or an identifier
- `status`: `read` or `unread`
- `subject`: *Someone replied to your yak* or *X people have voted on your yak/reply* or *New Herd*
- `thingID`: the identifier of the yak (or user) related to the notification
- `thingType`: `comment` or `yak` or `info`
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
- `allowContinue`: true/false
- `message`
- `expressions`: an array of regular expression strings

---

#**Endpoints**

###Getting region ase URLs

- `https://d3436qb9f9xu23.cloudfront.net/yikyakurl.json`
  - Purpose: fetches a list of base URLs per region.
  - Type: `GET`
  - Query: none
  - Response:
     - `configuration`
         - `default_endpoint`: `https://foo-api.yikyakapi.net/`
         - `endpoints`: an array of endpoint objects described below
             - `max_longitude`: number
             - `min_longitude`: number
             - `max_latitude`: number
             - `min_latitude`: number
             - `url`: `https://foo-api.yikyakapi.net/`

###Getting yak feeds

- `https://[region].yikyakapi.net/api/getMessages2`
  - Purpose: fetches the locations for the "peek" tab, the yak feed, and other misc info.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `bcEligible`: `1` or `0`
     - `bcEnabled`: `1` or `0`
     - `bcLat`
     - `bcLong`
     - `bcName`: ie `"Current Location"`
     - `canDM`: `1` or `0`
     - `featuredLocations`: an array of `PeekLocation` objects
     - `forceVerification`: `1` or `0`
     - `isVerified`: `1` or `0`
     - `messages`: an array of `Yak` objects
     - `otherLocations`: `[]` attow
     - `photosEnabled`: `1` or `0`
     - `yakarma`

- `https://[region].yikyakapi.net/api/hot`
  - Purpose: fetches the yak feed.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `messages`: an array of `Yak` objects, sorted by "hot"
     - `canDM`: `1` or `0`

- `https://[region].yikyakapi.net/api/getPeekMessages`
  - Purpose: fetches the feed for a peeked area.
  - Type: `GET`
  - Query:
     - `peekID`
     - `herdID`: usually the same as `peekID`
     - *`hot`: optional, true/false
     - general parameters
  - Response:
     - `messages`: an array of `Yak` objects

- `https://[region].yikyakapi.net/api/getAreaTops`
  - Purpose: fetches the top yaks in the given area.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `messages`: an array of `Yak` objects

###Getting comments

- `https://[region].yikyakapi.net/api/getComments`
  - Purpose: get comments for a given yak.
  - Type: `GET`
  - Query:
     - `messageID`
     - general parameters
  - Response:
     - `comments`: an array of `Comment` objects
     - `canDM`: `1` or `0`

### Getting information about a yak

- `https://[region].yikyakapi.net/api/getMessage`
  - Purpose: gets information about a yak given its identifier, useful for viewing the yak of a notification.
  - Type: `GET`
  - Query:
      - general parameters
      - `messageID`
      - `notificationType`: `vote` or `comment`
  - Response:
     - `messages`: an array of a single yak object.
     - `canDM`

###Getting user data

- `https://[region].yikyakapi.net/v1/user/[userID]`
  - Purpose: gets information about the current user.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `user`
         - `yakarma`
         - `isVerified`: true/false
         - `created`: unix ts
         - `basecamp`
             - `lat`
             - `lng`
             - `eligible`: true/false
             - `name`: *Current Location* attow
             - `enabled`: true/false
         - `nickname`
         - `id`: UUID representing you
         - `forceVerification`: true/false

- `https://[region].yikyakapi.net/v1/user/[userID]/nicknamepolicy`
  - Purpose: gets the valid handle policy.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `policy`
         - `minDigits`: `0` attow
         - `minAlpha`: `0` attow
         - `minLength`: `3` attow
         - `maxOther`: `0` attow
         - `maxLength`: `20` attow

- `https://[region].yikyakapi.net/v1/user/[userID]/nickname/[handle]`
  - Purpose: checks whether a handle is available.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `code`: `0` if available, `2` if not available

- `https://notify.yikyakapi.net/api/getAllForUser/[userID]`
  - Purpose: retrieves the notifications for the given user.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `data`: an array of `Notification` objects
     - `error`: `{}`
     - `status`: `ok`

- `https://[region].yikyakapi.net/api/getMyRecentYaks`
  - Purpose: get the user's recent yaks.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `messages`: an array of `Yak` objects

- `https://[region].yikyakapi.net/api/getMyTops`
  - Purpose: get the user's top yaks.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `messages`: an array of `Yak` objects

- `https://[region].yikyakapi.net/api/getMyRecentReplies`
  - Purpose: get yaks the user has recently commented on.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `messages`: an array of `Yak` objects

###Authenticating for chat

- `https://[region].yikyakapi.net/v1/layer/authenticate`
  - Purpose: Get the JWT ("identity token" as referred to by Layer) used to authenticate a user with [LayerKit](https://github.com/layerhq/releases-ios).
  - Type: `GET`
  - Query: general parameters
  - Response: `identity_token`
  - Body parameters (**JSON instead of URL encoded string**):
     - `userID`: your Yik Yak-given user identifier
     - `nonce`: the nonce given to you by LayerKit from the `requestAuthenticationNonceWithCompletion:` method

###Posting

- `https://[region].yikyakapi.net/api/sendMessage`
  - Purpose: posts a yak.
  - Type: `POST`
  - Query:
     - general parameters
  - Body parameters:
     - `hidePin`: `1` or `0`, `1` attow
     - `lat`
     - `long`
     - `message`: the yak's title
     - `useNickname`: `1` or `0`
     - `userID`
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/deleteMessage`
  - Purpose: deletes a yak.
  - Type: `GET`
  - Query:
    - `messageID`
    - general parameters
  - Response: `1` or `0`

- `https://signedup.yikyakapi.net/upload`
  - Purpose: gets the URL to upload a photo.
  - Notes: to upload a photo, **PUT** the uncompressed image data to the returned URL.
  - Type: `GET`
  - Query:
      - `s3_object_name`: probably just a random UUID
  - Response: the desired URL itself, raw text

###Commenting

- `https://[region].yikyakapi.net/api/postComment`
  - Purpose: posts a yak.
  - Type: `POST`
  - Query: general parameters
  - Body parameters:
     - `comment`: the body of the comment to post
     - `herdID`: `0` attow
     - `messageID`: the `messageID` of the yak to comment on
     - `useNickname`: `1` or `0`
     - `userID`
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/deleteComment`
  - Purpose: posts a yak.
  - Type: `GET`
  - Query:
     - `commentID`
     - general parameters
  - Response: `1` or `0`

###Voting

- `https://[region].yikyakapi.net/api/likeMessage`
  - Purpose: upvotes or clears the upvote of a yak.
  - Type: `GET`
  - Query:
     - `messageID`
     - general parameters
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/downvoteMessage`
  - Purpose: downvotes or clears the downvote of a yak.
  - Type: `GET`
  - Query:
     - `messageID`
     - general parameters
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/likeComment`
  - Purpose: upvotes or clears the upvote of a comment.
  - Type: `GET`
  - Query:
     - `commentID`
     - general parameters
  - Response: `1` or `0`
  
- `https://[region].yikyakapi.net/api/downvoteComment`
  - Purpose: downvotes or clears the downvote of a comment.
  - Type: `GET`
  - Query:
     - `commentID`
     - general parameters
  - Response:  `1` or `0`

###Registration

- `https://[region].yikyakapi.net/api/registerUser`
  - Purpose:
  - Type: `GET`
  - Query:
     - `amplitudeID`: similar to `userID` but not the same
     - general parameters
  - Response: `1` or `0`

- `https://[region].yikyakapi.net/api/startVerification`
  - Purpose: begin new user verification
  - Type: `POST`
  - Query:
     - `country`: ie `USA`
     - `number`: the phone number formatted like `(XXX) XXX-XXXX`
     - `prefix`: the country code
     - `type`: `sms` attow
  - Response:
      - `token`: a token for use in `/api/verify`

- `https://[region].yikyakapi.net/api/verify`
  - Purpose: conclude new user verification
  - Type: `POST`
  - Query:
     - `code`: the 4 digit code that was sent via SMS
     - `token`: the token returned from `/api/startVerification`
     - `userID`
  - Response:
      - `success`: true/false

###Profiles

- `https://omega.yikyakapi.net/v1/layer/profile/[personaID]`
  - Purpose: gets the Layer identifier of a user given their "persona" identifier.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `layerID`
     - `personaID`

- `https://omega.yikyakapi.net/v1/user/profile/[personaID]`
  - Purpose: gets the profile information for a given user.
  - Type: `GET`
  - Query: general parameters
  - Response:
     - `personaID`
     - `bioSet`: `true` or `false`, whether the user has a bio
     - `bio`: bio string or `null`
     - `yakarma`: number
     - `nickname`: yik yak handle
     - `externalProfilesSet`: `true` or `false`
     - `photoSet`: `true` or `false`, whether the user has an avatar
     - `externalProfiles`: array of profile data or `null`
         - `account`: username/handle
         - `key`: social network name, eg Snapchat
         - `url`: social media URL
         - `network`: `1`

- `https://omega.yikyakapi.net/v1/user/photo/[personaID]/0`
  - Purpose: gets the profile image data for a given user.
  - Type: `GET`
  - Query:
     - `size`: the width in pixels for the returned image
  - Response: the image data

- `https://omega.yikyakapi.net/v1/user/photo/[personaID]`
  - Purpose: upload your avatar.
  - Type: `POST`
  - Query: general parameters
  - HTTP body: the image data (`image/png`)
  - Response: none, code 200


- `https://omega.yikyakapi.net/v1/user/profile/bio/[userID]`
  - Purpose: update your profile bio.
  - Type: `POST`
  - Query: general parameters
  - Body parameters:
     - `yakarma`: number, yakarma increase value
     - `bio`: string, the new bio text
  - Response: none, code 200

- `https://omega.yikyakapi.net/v1/user/profile/external/[userID]`
  - Purpose: update your profile social media.
  - Type: `POST`
  - Query: general parameters
  - Body parameters:
     - `yakarma`: number, yakarma increase value
     - `externalProfiles`: array of data like so
         - `key`: social media name, eg `Snapchat`
         - `network`: `1`
         - `account`: the social media account username
  - Response: none, code 200

###Misc

- `https://www.yikyak.com/api/auth/initPairing`
  - Purpose: get a code to authenticate for yik yak web.
  - Type: `POST`
  - Query: general parameters
  - Response:
      - `pin`: the code
      - `ttl`: 60 attow, certainly the lifetime of the code in seconds

- `https://[region].yikyakapi.net/api/logEvent`
  - Purpose: probably used internally to log events like "application opened" etc.
  - Type: `POST`
  - Query: general params
  - Body parameters:
      - `eventType`
      - `userID`
  - Response: `1` or `0`

- `https://content.yikyakapi.net/refreshers/locate`
  - Purpose: unknown
  - Type: `GET`
  - Query: `latitude`, `longitude` 
  - Response: `{}`

- `https://notify.yikyakapi.net/api/updateBatch`
  - Purpose: unknown, possibly to batch mark notifications as read
  - Type: `POST`
  - Query: general parameters
  - Body parameters:
     - `notificationIDs[]`
     - `status`: `read` or `unread`
     - `userID`
  - Response:
     - `data`: not present attow but I'm betting it's here. ~~an array of `Notification` objects~~
     - `error`: `{}`
     - `status`: `ok`

- `https://notify.yikyakapi.net/api/updateStatus`
  - Purpose: mark a notification as read or unread.
  - Type: `POST`
  - Query: general parameters
  - Body parameters:
     - `notificationID`
     - `parentID`: same as userID? unknown
     - `status`: `read` or `unread`
     - `userID`
  - Response:
     - `data`: `4` attow
     - `error`: `{}`
     - `status`: `ok`

- `https://[region].yikyakapi.net/api/contactUs`
  - Purpose: used to send feedback or ask for help
  - Type: `POST`
    - Query: general parameters
  - Body parameters:
     - `category`: the category chosen from the app.
     - `email`: the input email address
     - `logs`: a UUID, not sure what of
     - `message`: the message body
     - `userID`
  - Response: 200

- `https://content.yikyakapi.net/configurations/locate`
  - Purpose: retrieves configuration settings for the app.
  - Note: returns `304` if nothing is new
  - Type: `GET`
  - Query: (all self explanatory)
     - `lat`
     - `lng`
     - `yakkerID`
  - Response:
     - `configuration`
        - `basecamp`
            - `tutorialUrl`
        - `defaultTab`: `0` attow
        - `directMessaging`
            - `isEnabled`: true/false
            - `featureHightlightDisplaySessionThreshold`: `0` attow
            - `replaceShareWithMessageInFeed`: true/false
        - `drafts`
            - `enabled`: true/false
        - `endpointUrl`: ie `https://us-central-api.yikyakapi.net/api`, appears to be used for voting but not for fetching the feed
        - `googleAnalytics`: not worth documenting imo
        - `identity`: mostly true/false stuff
            - `isEnabled`
            - `shouldDefaultHandleUsage`
            - `isIdentityCreationRequired`
            - `featureHighlightDisplaySessionThreshold`: `0` attow
        - `pinging`
            - `getStatusMaxRetryCount`: `10` attow
            - `maxNumberOfRecents`: `6` attow
            - `getStatusPollingInterval`: `1` attow
            - `enabled`: true/false
        - `rating`
            - `ratingRetryInterval`
            - `ratingThreshold`
            - `shouldPromptForRating`: true/false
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
            - `enableVoteChanging`: true/false
            - `yakarmaIncreaseValue`: `1` attow
        - `webAuthentication`
            - `endpointUrl`: `https://www.yikyak.com` attow
            - `minimumThreshold`: `1` attow
        - `webClient`
            - `yakMadnessEnabled`: true/false, false attow
        - `yikYakRepApplicationConfiguration`
            - `applicationUrl`: `http://goo.gl/forms/jgjkAodnqy` attow
            - `entryText`: `Apply to Be a Yik Yak Campus Rep` attow
            - `yakarmaThreshold` `30000` attow
        - `hash`: a hash string