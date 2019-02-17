![](https://imgur.com/PtqYmK3.png)
..........
### Request
##### Header
    {ds73he8jd0djd30}
##### Body
    {0}

### Response (Success)
    {
        result: "success"
    }

### Response (WrongToken) '401'
    {
        result: "Unauthorized"
    }
### Response (NoneOfChoices) '400'
    {
        result: "Bad Request"
    }
### Response (RepeatedVote) '400'
    {
        result: "Bad Request"
    }
### Response (ExpiredCampaign) '410'
    {
        result: "Gone"
    }
### Response (WrongParametre) '400'
    {
        result: "Bad Request"
    }
