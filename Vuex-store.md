state:
|key|content|
|----|----|
|token|token to use for api|
|profiles|profiles array|

getters:
|key|content|
|----|----|
|authenticated|true if token != ""|

method:
|name|param|return|
|---|---|---|
|login|{username, password}|promise|
|logout||redirect to index|
|register|{username, password, lastname, firstname, email}|promise|
|getProfile|id|promise containing profile|
