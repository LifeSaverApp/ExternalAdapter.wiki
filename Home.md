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