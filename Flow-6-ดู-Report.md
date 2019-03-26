![](https://github.com/rubiiruby/SOA2019_Group11/blob/master/wiki-resources/report.png)

### POST /report/:campaignId

### Request
##### Header
    {
        "Authorization": "Bearer {{TOKEN}}"
    }
##### Body
    {}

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
