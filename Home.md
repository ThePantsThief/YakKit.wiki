#**Notes**
- The API interprets dates from strings in the format `2015-01-01T00:00:00.000` (as opposed to UTC epoch time or something) unless otherwise specified
- An * indicates a `nullable` or optional value of a model object.
- The iOS `User-Agent` is `Yik Yak/2.10.3 (iPhone; iOS 9.X.X; Scale/X.00)` where the `Scale is either 2 or 3, and the version is your iOS version.

#**Table of Contents**

- Base URLs
- Endpoints
- Common parameters
- Data Model
  - Notifications
  - Posts
  - Comments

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

###Notifications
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

#**Endpoints**

- `https://notify.yikyakapi.net/api/getAllForUser/[userID]`
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters:
    - `userID`: yep, part of the endpoint AND a parameter…
    - `userLat`
    - `userLong`
    - `horizontalAccuracy`
    - `verticalAccuracy`
    - `altitude`
    - `floorLevel`
    - `speed`
    - `course`
    - `salt`
    - `hash`
  - Response:
    - `data`: an array of `Notification` objects
    - `error`: `{}`
    - `status`: `ok`, unknown
- `https://content.yikyakapi.net/api/refreshers/locate`
  - Type: `GET`
  - Headers: `Cookie`
  - Parameters: none
  - Response: `{}`

- `https://content.yikyakapi.net/api/configurations/locate`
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
        - `enabled`: `true`/`false`
      - `endpointUrl`: ie `https://us-central-api.yikyakapi.net/api`, not necessarily the endpoint used
      - `googleAnalytics`: not worth documenting imo
      - `rating`
      - `ratingThreshold`
      - `shareThreshold`
      - `threatChecks`: an array of `ThreatCheck` objects
      - `verification`
      - `voting`
        - `
      - `webAuthentication`
        - `
        - `
      - `yikYakRepApplicationConfiguration`
        - `
        - `
        - `
    - `hash`: a hash string
- `https://notify.yikyakapi.net/api/








