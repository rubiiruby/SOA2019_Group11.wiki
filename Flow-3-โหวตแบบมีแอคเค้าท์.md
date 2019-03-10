![](https://imgur.com/PtqYmK3.png)

### Request
##### Header
    {
        "Authorization": "Bearer {{TOKEN}}"
    }
##### Body
    {
        "choiceId": {{CHOICE}}
    }

### Response (Success) `200`
    {
        "voted": {{CHOICE}}
        "result": "success"
    }

### Response (WrongToken) `401`
    {
        "result": "Unauthorized"
    }
### Response (NoneOfChoices) `400`
    {
        "result": "Bad Request"
    }
### Response (RepeatedVote) `400`
    {
        "result": "Bad Request"
    }
### Response (ExpiredCampaign) `410`
    {
        "result": "Gone"
    }
### Response (WrongParametre) `400`
    {
        "result": "Bad Request"
    }
