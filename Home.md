
--Aprendendo HTTPParty

https://github.com/thiagomarquessp/httpartyforall


https://test-eng-api.herokuapp.com/claim_challenge

Accept

application/json

{
    "allowed": "true",
    "message": "Follow the path",
    "path": "/first_step",
    "token": "xyx",
    "uptime": 56098344
}

---
https://test-eng-api.herokuapp.com/first_step

Accept
application/json

token
xyx

{
    "message": "Access granted. Please use the following as a query param to proceed: firstKey: redKey",
    "path": "/second_step",
    "hash": "faff9c9d01bc698e84966e4dff04d9255d76bfe8"
}

---
https://test-eng-api.herokuapp.com/second_step?firstKey=redKey

Accept
application/json

token
xyx


{
    "message": "You have the right key and the right token! You shall progress.",
    "path": "/last_step",
    "nextMethod": "post with body"
}


