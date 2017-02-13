# INTRODUCTION TO SERVICE DESIGN AND ENGINEERING
# FINAL PROJECT
# ## External Adapter Service

This service is responsible for interacting with external APIs, such as Quotesondesign API and Forismatic API, for requesting data through their APIs. It links the application to the outside world in terms of data. Developed using REST architectural style. It is used to give the user motivational quotes whenever a goal is met or not.

## Service Endpoints
### 1. GET /introsde/adapter/getQuote

Gets random quote from Quoteondesign API.

[Try](https://externaladapter.herokuapp.com/introsde/adapter/getQuote)

e.g:

```
{  
   "quote":"Computer design is quite often merely bad design done on a computer. ",
   "author":"Mike Hicks",
   "id":940,
   "permalink":"http://quotesondesign.com/?p=940"
}
```

### 2. GET /introsde/adapter/getQuote2

Gets random quote from Forismatic API.

[Try](https://externaladapter.herokuapp.com/introsde/adapter/getQuote2)

e.g:

```
{  
   "quoteText":"The truth is always exciting. Speak it, then. Life is dull without it. ",
   "senderLink":"",
   "senderName":"",
   "quoteLink":"http://forismatic.com/en/27ca9e6162/",
   "quoteAuthor":"Pearl Buck"
}
```

### 3. GET /introsde/adapter/getPictureUrl

Gets image link from Instagram API.

[Try](https://externaladapter.herokuapp.com/introsde/adapter/getPictureUrl)

e.g:

```
{  
   "low_resolution_url":"https://scontent.cdninstagram.com/t51.2885-15/s320x320/e35/15538202_304470796616386_372744943011102720_n.jpg?ig_cache_key=MTQxNDkwOTQzODQ2NDUxMzgwMg%3D%3D.2",
   "standard_resolution_url":"https://scontent.cdninstagram.com/t51.2885-15/s640x640/sh0.08/e35/15538202_304470796616386_372744943011102720_n.jpg?ig_cache_key=MTQxNDkwOTQzODQ2NDUxMzgwMg%3D%3D.2",
   "link_instagram":"https://www.instagram.com/p/BOixKNFBlcKw5duLdSdHpzbJa6LUuMUjpW85400/",
   "random_tag":"trenzodex"
}
```