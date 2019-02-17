![](https://imgur.com/dTEod7x.png)
![](https://imgur.com/a/cZFeNcq.png)

### POST path/user/signup

### Request
##### Header
    {}
##### Body
    {
        "Firstname": "Phayut",
        "Lastname": "Chan-o-cha",
        "Email": "phayut@thai.com",
        "PhoneNo": "0912345678"
    }

### Response (Success) `StatusCode: 201`
    {
        "fullname": "Phayut Chan-o-cha",
        "Email": "phayut@thai.com"
    }

### Response (Failure Wrong Parameter) `StatusCode: 401`
    {
        "error": "WrongParametre"
    }