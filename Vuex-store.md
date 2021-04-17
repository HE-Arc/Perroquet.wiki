state:
|key|content|
|----|----|
|token|token to use for api|
|profiles|profiles array|
|filter|currently set filter|
|userId|id of current user|
|messages|list of messages|
|message|parent message of messages|

getters:
|key|content|
|----|----|
|authenticated|true if token != ""|

method:
|name|param|return|
|---|---|---|
|login|{username, password}|promise|
|logout|||
|register|{username, password, lastname, firstname, email}|promise|
|getProfile|id|promise containing profile|
|saveProfile|{id, formdata}|promise|
|addMessage|formdata|promise|
|getProfileMessages|profileId|profile containing messages|
|getChildMessages|messageId||
|passwordResetLink|{email}|promise|
|passwordReset|{password, token}|promise|
|filter|filter||
|addLike|messageId|promise|
|removeLike|messageId|promise|
|getFolloe|userId|promise containing follows|
|getFolloer|userID|promise containing followers|
|follow|userID|promise|
|unFollow|userID|promise|
