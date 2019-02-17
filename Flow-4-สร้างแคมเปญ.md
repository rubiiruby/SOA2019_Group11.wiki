![](https://imgur.com/q7su5Ei.png)

### Request
##### Header
    {
        "Authorization": "Bearer {{TOKEN}}"
    }
##### Body
    {
        "name": "2020 United States presidential election",
        "detail": "Tuesday, November 3, 2020",
        "expiredDate": "30/11/2020",
        "image": "https://newsatjama.files.wordpress.com/2018/12/Badge-USA-Election-2020-ThinkstockPhotos-876945862.jpg"
        "choices": [
            {
                "imageurl": "https://gph.is/1IVpQg3",
                "name": "Donald Trump",
                "detail": "I have a great relationship with the blacks"
                "vote": 0
            },
            {
                "imageurl": "https://gph.is/1dUfA4O",
                "name": "Barack Obama",
                "detail": "Money is not the only answer, but it makes a difference."
                "vote": 1
            }
        ]
    }

### Response (Success) `StatusCode: 200`
    {
        "result": "success"
    }

### Response (WrongToken) `StatusCode: 401`
    {
        "result": "Unauthorized"
    }
### Response (NoChoices) `StatusCode: 400`
    {
        "result": "Bad Request"
    }
### Response (NotAUniqueName) `StatusCode: 400`
    {
        "result": "Bad Request"
    }
### Response (WrongExpiredDate) `StatusCode: 400`
    {
        "result": "Gone"
    }
### Response (WrongParametre) `StatusCode: 400`
    {
        "result": "Bad Request"
    }
