![](https://imgur.com/j6SDSJF.png)

### POST /campaign/:id/vote

### Request
##### Header
    {
        "Authorization": "Bearer {{TOKEN}}"
    }
##### Body
    {
        "choiceId": {{CHOICE}}
    }

### Response (Success) `StatusCode: 200`
    {
        "vote": {{CHOICE}}
        "result": "success",
        "otp": "3252632": 
    }

### Response (wrong phone number) `StatusCode: 401`
    {
        "result": "Unauthorized"
    }