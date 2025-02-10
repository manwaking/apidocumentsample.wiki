This is the technical writing
# API document
## introduction
what is stipe, what is api all about REST/SOAP, use this api for...financial services of online stores
## how to connect to this api
Base url:
you also need to register, account on stripe.com to be able to get full access
## how to authentication to stripe
gothere..do that obtain api key ..
authentication support
bearer token
put `exampl`e
`GET`
## request
what request we can use
## response
what `r`espon`s`e we can expect
## schema
## functionality
what you can do with this api

as a developer using api, you 

{{baseUrl}}/v1/balance

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "aud",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "aud",
            "source_types": {
                "card": 0
            }
        }
    ]
}
## this when use should use it, optional/mandatory, do u ave predefined values enter an example.
