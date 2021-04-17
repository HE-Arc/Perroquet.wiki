|route||
|---|---|
|/|redirect /discover|
|/index|redirect /discover|
|/discover|Discover|
|/home|Home|
|/friends|Friends|
|/signin|Signin|
|/login|Login|
|/passwordResetLink|PasswordResetLink|
|/reset-password/:token|ResetPassword|
|/profile/:pId|Profile|
|/profile|redirect /profile/[current user id]|
|/follow/:pId|Follow|
|/Follow|redirect /Follow/[current user id]|
|/follower/:pId|Follower|
|/Follower|redirect /Follower/[current user id]|
|/logout|call logout on store and redirect /|
|/settings|Settings|
|*|404|
