![](https://github.com/rubiiruby/SOA2019_Group11/blob/master/wiki-resources/get%20result%201.jpg)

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