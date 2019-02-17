![](https://i.imgur.com/zNEY8dJ.png)

### GET /campaign/:id/result

### Request
##### Header
    {}
##### Body
    {}

### Response (Success) `StatusCode: 200`
    {
        "campaign": 123,
        "cadidateScore": [
            {
                "imageurl": "xxxxx",
                "fullname": "Phayut Chan-o-cha",
                "voteresult": 0
            },
            {
                "imageurl": "yyyyy"
                "fullname": "GM USER"
                "voteresult": 67,000,000
            },
            {
                "imageurl": "zzzzz"
                "fullname": "CM USER"
                "voteresult": 112
            }
        ]
    }

### Response (Failure campaign in voting) `StatusCode: 401`
    {
        "error": "Campaign in voting"
    }