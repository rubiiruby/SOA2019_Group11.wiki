![](https://imgur.com/dTEod7x.png)

### Request
##### Header
    {
        "Authorization": "Bearer {{TOKEN}}"
    }
##### Body
    {
        "campaignId": {{CAMPAIGN_ID}}
    }

### Response (Success) `StatusCode: 200`
    {
        "visitor": 12,
        "voted": 10,
        "result": [
            {
                "id": 1,
                "score": 3,
                "percent": 30.00
            },
            {
                "id": 2,
                "score": 7,
                "percent": 70.00
            }
        ]
    }

### Response (WrongToken) `StatusCode: 401`
    {
        "result": "Unauthorized"
    }

### Response (not own a campaign) `StatusCode: 401`
    {
        "result": "Unauthorized"
    }
