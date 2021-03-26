# list of all methods: 
* setUserAgent("string")
* setMethod("get") // setMethod("post")
* setUrl("http://google.com")
* setTimeOut(5000) //milliseconds
* verifyHost(true or false) // for sites with ssl
* followRedirects(true or false)
* maxRedirects(5) // int max redirects to follow
* doDebug(true or false) // set CURLOPT_VERBOSE to true or false
* addParameter("name","value") // add parameter in request
* addHeader("name","value") // add header -> name: value
* addHeader("name") // add header -> name;
* execute() // execute request // return Response
* reset() // reset curl
---
### static functions
* Request::get("http://google.com") // get url // return Response
* Request::get("http://google.com",true) // get url and verify host // return Response
* Request::get("http://google.com",false,4) // get url and do NOT verify host, with max redirect 4 // return Response


## Response
Response class has 3 variables
* URL
* body
* response_code

when return response all of these 3 variables filled