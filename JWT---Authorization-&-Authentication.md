[What is JWT Authorization - Video](https://www.youtube.com/watch?v=soGRyl9ztjI) 
### [What is JWT Authorization - Video](https://www.youtube.com/watch?v=soGRyl9ztjI) 


## JWT Best Security Implementation

JWT can be described as a `Value Token` 

My understanding was this:

* Store JWT is an HTTPonly cookie.
*  In that JWT, store a hashed version of an XSRF token.
* Send the client the XSRF token when they sign in so they can store it in local storage
* Later when the client sends requests, the JWT is automatically sent with each request via cookies and then you also send the XSRF token via a header or query variable, and on the server-side, re-hash to compare to what's in the JWT on the server

Your JWT is protected from being stolen in an XSS and you're protected from XSRF. XSS could still execute on your browser but could only do damage for that session in the browser. Ultimately, You couldn't stop someone from writing a really detailed script that just ran on your browser, so conventional safeties to protect from XSS are still needed by the web developer.

## Resources (Video and Articles)


[What is the Structure of JWT  - Video](https://youtu.be/_XbXkVdoG_0)

[Token Based Authentication for Single Page Apps (SPAs) - Article](https://stormpath.com/blog/token-auth-spa)

[Where to Store your JWTs – Cookies vs HTML5 Web Storage - Article](https://stormpath.com/blog/where-to-store-your-jwts-cookies-vs-html5-web-storage)

[Build Secure User Interfaces Using JWT - Article](https://stormpath.com/blog/build-secure-user-interfaces-using-jwts/)

[JWT Toturial using NodeJs & React - Video](https://youtu.be/Yh5Lil03tpI)
* Refresh Token
* Invalidated Token
* Auto Refresh Token

[The Ultimate Guide to handling JWTs on frontend clients - Article](https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/)

[React Authentication: How to Store JWT in a Cookie - Article](https://medium.com/@ryanchenkie_40935/react-authentication-how-to-store-jwt-in-a-cookie-346519310e81)

[Summarized flow to use JWT and protect against CSRF attack - Article](https://stackoverflow.com/a/37922614)