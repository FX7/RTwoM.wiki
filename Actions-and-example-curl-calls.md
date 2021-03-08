All existing actions and an example curl call for every action is descriped in these pages.

Every action will be available in a specific context (PLAYER, WORLD, SCRIPT) and in a specific access method (GET, POST).

Every read only access is made via GET and every chaning request is made via POST.

All requests must provide a valid  appName in the http header and a valid appKey.

curl example:

-H "App-Name: testApp" -H "App-Key: 1234-abcd"