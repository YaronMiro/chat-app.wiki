## JWT Authorization
JWT can be described as a Value Token and it is part of the `Authorization` process.

It is been generated after the `Authentication` process took place and was successful. The authentication process is been evaluated by providing identification credentials such as login token or name & password to authenticate.

For further information see the video presentation of [What is JWT Authorization](https://www.youtube.com/watch?v=soGRyl9ztjI), really well explained.
You can also see the [Wikipedia - JSON_Web_Token](https://en.wikipedia.org/wiki/JSON_Web_Token)

## Structure of JWT

A JWS (the most common type of JWT) contains three parts separated by a dot (.).

The first two parts (the "header" and "payload") are Base64-URL encoded JSON, and the third is a "cryptographic signature".

For Example `eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoiSm9lIENvZGVyIn0.5dlp7GmziL2QS06sZgK4mtaqv0_xX4oFUuTDh1zHK4U`

1. **Header**  `eyJhbGciOiJIUzI1NiJ9`
2. **Payload**  `eyJuYW1lIjoiSm9lIENvZGVyIn0 `
3. **Signature** `5dlp7GmziL2QS06sZgK4mtaqv0_xX4oFUuTDh1zHK4U`

For further information see the video presentation of [What is the Structure of JWT](https://youtu.be/_XbXkVdoG_0), really well explained.

## Storing JWT

* For further information read the article [Where to Store your JWTs – Cookies vs HTML5 Web Storage](https://stormpath.com/blog/where-to-store-your-jwts-cookies-vs-html5-web-storage), really well explained.

## JWT Best Security Practices

* Store JWT is an HTTPonly cookie.
* In that JWT, store a hashed version of an XSRF token.
* Send the client the XSRF token when they sign in so they can store it in local storage
* Later when the client sends requests, the JWT is automatically sent with each request via cookies and then you also send the XSRF token via a header or query variable, and on the server-side, re-hash to compare to what's in the JWT on the server

Your JWT is protected from being stolen in an XSS and you're protected from XSRF. XSS could still execute on your browser but could only do damage for that session in the browser. Ultimately, You couldn't stop someone from writing a really detailed script that just ran on your browser, so conventional safeties to protect from XSS are still needed by the web developer.

The following resources have further information on securing your client and service from `XSS` or `CSRF\XSRF` attacks

**Resources:**
* [Token Based Authentication for Single Page Apps (SPAs) - Article](https://stormpath.com/blog/token-auth-spa)
* [Build Secure User Interfaces Using JWT - Article](https://stormpath.com/blog/build-secure-user-interfaces-using-jwts/)
* [The Ultimate Guide to handling JWTs on frontend clients - Article](https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/)
* [React Authentication: How to Store JWT in a Cookie - Article](https://medium.com/@ryanchenkie_40935/react-authentication-how-to-store-jwt-in-a-cookie-346519310e81)

## JWT Tutorials using Node.js & React
The [JWT Vidoe Tutorial using NodeJs & React](https://youtu.be/Yh5Lil03tpI) will cover the usage of:
* JWT Token
* Refresh Token
* Auto Refresh Token   

The following video series [NodeJS API Authentication](https://www.youtube.com/watch?v=KiNBhjeMI4Y&list=PLdHg5T0SNpN0ygjV4yGXNct25jY_ue70U) (20 episodes) demonstrates the usage on a node.js.

The following video series [Role Based Access Control](https://www.youtube.com/watch?v=-Md2fOgQEbk&list=PLdHg5T0SNpN2Tw-PL7dvwLQS6mx4Z5PH9) (13 episodes) demonstrates the usage on a node.js.

The following article [React Authentication: How to Store JWT in a Cookie](https://medium.com/@ryanchenkie_40935/react-authentication-how-to-store-jwt-in-a-cookie-346519310e81) demonstrates the usage of JWT with React.

