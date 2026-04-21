====== Ticketweb system design ======


The ticket web system has two primary parts:

  - The authorization system
  - The set of applications

The following is a diagram of how the parts interrelate.

{{ :it:internal:ticketweb:System overview.svg | Why no title}}

The connections between the components in the diagram are of different types. The following table summarizes these types:

^ Component connection #  ^ Connection type ^
| 1                       | LDAP            |
| 2                       | DB              |
| 3                       | HTTP            |
| 4                       | HTTP            |
| 5                       | HTTP            |
| 6                       | File system     |
| 7                       | HTTP            |
| 8                       | HTTP            |
| 9                       | Unspecified     | 

The web server always does one of three things, depending on the connection between it and the web browser.

    - Reverse proxies
    - Serves static JSON data
    - Serves static web page data (i.e HTML/CSS/Javascript)

The following specifies the function of the web server for each of the connections between it and the web browser.

^ Connection # ^ Web server function          ^
| 3            | Reverse proxies              |
| 5            | Reverse proxies              |
| 7            | Serves static JSON data           |
| 8            | Serves static web page data  |

We can divide all operations operations in the system into two distinct categories:

  - Back end
  - Front end

===== Back end operations =====

A back end operation is an operation that is performed by either the the auth system or an application server.

==== Auth System operations ====

The auth system is a python module that serves as the basis of a stand-alone web-service. The auth system is capable of four HTTP operations and one operation which can be employed by the OS.

^ Operation ^ Type ^ Intended employer |
| Login     | HTTP | Web browser (through proxy) |
| Request API token (i.e. a JWT token for use with the application server) | HTTP | Web browser (through proxy) |
| Delete session | HTTP | Web browser (through proxy) |
| Fetch RSA Public Key | HTTP | Application server |
| Prune sessions | Invocation of module function by OS | OS |

The operations intended for use by by the browser will all be proxied by the web server. However all of the HTTP operations have a url path. In the case of the first three operations (//Login//, //Request API token//, and //Delete session//), the url paths are needed by the web server in order for it to proxy. We cannot say, at this point, what external URL paths will be presented to the browser, because those can vary depending on how each application server is designed. The URL path of the //Fetch RSA Public Key// operation is needed by the application server. I can't think of any particular reason to proxy this but it could happen, and if it does, once again, there will be an external path different from the internal one.

Also the port numbers which the token server and the different application servers will listen on, are deployment decisions.

The following table lists the URL paths and the request types of the HTTP operations.
 
^ Operation ^ URL path                        ^ HTTP Request type  ^
| Login     | /sessions/<application name>    | POST           |
| Request API token | /sessions/<application name>  | GET      |
| Delete session    | /sessions/<application name>  | DELETE   |
| Fetch RSA public key | /pubkeys/<application name> | GET     |





=== Login ===

The login operation begins with an HTTP POST request from the browser to the authorization server, creates session in the session DB and returns a response with no body and a cookie with the session ID as its value. 

The following is a flowchart depicting the login operation.

{{ :it:internal:ticketweb:login.svg |}}

The following table describes each step in detail.

^ Step ^ Description                                                                    ^ Component connection ^
| A    | Brower sends a login request to the session auth server. The login request is always a POST operation. The credentials are in the body of the request, in JSON form. | 3 |
| B    | Using a service account, the user distingued name matching with the credentials is looked up using the Queen's AD LDAP database. | 1 |
| C    | The credentials are validated                                                                                                     | 1 |
| D    | New session is created in the session DB, with a randomly-generated session ID                                                    | 2 |
| E    | Auth server responds with status code 200 and a session cookie (the value of which will be the session id) included in the response header                                        | 3 |
| F    | Auth server responds with status code 401 | 3 |                                                                                           
| G    | Auth server responds with status code 400 | 3 |

=== Request API token ===

This operation begins with an HTTP GET request from the browser to the auth server. This will only succeed if the browser includes a valid session cookie in the request headers. If successful, the following three things will happen
  - A newly generated API token is returned as the response body
  - Session data is renewed in the session DB and a renewed session cookie is included in the reponse.
  - The status code of the response will be 200

The following is a flowchart depicting the operation.

{{ :it:internal:ticketweb:API_token.svg |}}

The following table describes each step in detail.

^ Step ^ Description                                                                    ^ Component connection ^
| A    | Browser sends an API token request to the session auth server. | 3 |
| B    | auth server acquires, from the session storage DB, the LDAP user distinguished name corresponding with the session id. | 2 |
| C    | auth server generates a JWT token with the LDAP user distinguished name acquired in step B as its claim. The lifetime of the token will be approximately five minutes. | |
| D    | The session in the session storage DB is updated to have its expiry renewed (typically this will be be set to two weeks from the present date+time). | 2 |
| E    | The auth server sends an HTTP response back to the web browser. The response has a renewed session cookie in its headers (it's value is the same as the value of the request cookie, and expiry was determined in step D). The body of the response is the value of the JWT token determined in step C. HTTP status code in the response will be set to 200 | 3 |
| F | No body will be returned in the response. The status code of the response will be 401. | 3 |

=== Delete session ===

This operation begins with an HTTP DELETE request from the browser to the auth server. This operation will always be successful (unless the server throws an exception, in which case it will result in a 500 response). If the server sends a session cookie in it's headers, any corresponding session will be removed from the session DB (there will be at most 1). The server then responds with status code 200 and the response will include a session cookie with a blank value and a past expiry date.

The following is a flowchart depicting the operation.

{{ :it:internal:ticketweb:delete_session.svg |}}

The following table describes each step in detail.

^ Step ^ Description                                                                    ^ Component connection ^
| A    | Auth server receives session delete request in the form of an HTTP DELETE request. | 3 |
| B    | Delete all sessions matching the id of the value of the cookie in the request. (There can be at most 1) | 2 |
| C    | Respond with status code 200. The response will include a session cookie with a blank value and a past expiry date. | 3 |

=== Fetch RSA Public Key ===

This operation begins with an HTTP GET request from the browser to the auth server. The server then responds with the public key needed to validate the API tokens that it generates.

The following is a flowchart depicting the operation.

{{ :it:internal:ticketweb:fetch_pub_key.svg |}}

The following table describes each step in detail.

^ Step ^ Description                                                                    ^ Component connection ^
| A    | Application server sends GET request for public key                            | 4                    |
| B    | Token server responds with the requested public key as the response body. The status code of the response will be 200. | 4                    |

=== Prune sessions ===

This operation removes expired session data from the session DB. It is not invoked with an HTTP request. Instead the OS is expected to periodically run the following command:

   <path to python executable>/python -c "from token_server import sessions; sessions.prune_old_sessions()"
   
Note that the token server is actually a python module, and if it has been installed in a virtual environment, the command will then become

   <path to python venv>/bin/python -c "from token_server import sessions; sessions.prune_old_sessions()"
   
Note that a virtual environment should be used when developing and, if you are deploying the module system-wide, and it is not being installed as an OS package, you should once again be using a virtual environment. In other words, if you have to ask, you should install the module in a virtual environment.

==== The application Server operation pattern ====

An application server may have multiple operations. In general, however, any such operation will conform to this standard pattern.

The following is a flowchart depicting any such operation.

{{ :it:internal:ticketweb:app_server_request.svg |}}

The following table describes each step in detail. Note that step //B// relies upon on the //Fetch RSA Public Key// Authentication Server operation.

^ Step ^ Description ^ Component connection ^ Authentication Server Operation ^
| A    | Browser sends HTTP request to application server The HTTP request can be of any type (e.g. GET, POST, PUT, or DELETE), however for any such request, an "Authorization" header must be included and this header must have a bearer token for its value. | 5 | |
| B     | Application server fetches public key needed to validate the token from the auth server. | 4 | Fetch RSA Public Key |
| C     | Application server validates the token using the public key and extracts the claim from the token, which will be an LDAP user distinguished name. | | |
| D     | If the request had a body, the operation may need to validate it. The shared data will probably be involved in this process. It will probably have already been loaded from the file system when the app server started (component connection 6). | | |
| E     | Application server performs requested operation on behalf of the user claimed by the token. Often this will involve an external system (e.g. the RT ticket system) | 9 | |
| F     | Application server responds with an appropriate 4xx response code indicating the error that occured. The application may also return error code 500 in some circumstances. | 5 | |
| G     | Application server responds with an appropriate 2xx response code and appropriate data in the response body. | 5 | |
| H     | Application server respond to request with a 4xx or 500 status code  | 5 | | 
| I     | Application server responds to request with a 401 status code | 5 | |

A. Browser sends HTTP request to application server The HTTP request can be of any type (e.g. GET, POST, PUT, or DELETE), however for any such request, an "Authorization" header must be included and this header must have a value that looks like //Bearer <API token>// for its value.

===== Front end operations =====

We can only describe the most basic types of operations that a front end will //typically// perform, since every front end will be different.

==== Basic usage pattern ====


The following diagram depicts the usual flow of events that occur after navigating to the a web page in the app, filling out a form, and then clicking on a submit button.

{{ :it:internal:ticketweb:frontend_usual_operation.svg |}}

^ Step ^ Description ^ Component connection ^ Back end Operation ^
| A    | User nagivates to web page | 
| B    | Browser fetches front end app  | 8 |
| C    | Front end app fetches shared static data as part of part of app initialization process . | 7 |
| D    | As part of the page-routing system, an application token request occurs. If this succeeds, the session will also be renewed. | 3 | Request API token |
| E    | Session application data (e.g. user real name, email, etc.) is loaded from the application server, using the token acquired in step D. | 5 | Application server pattern |
| F    | Front end app routes to intended page |
| G    | User uses the web page (e.v. fills out a form) and initiates an action (e.g. presses submit). |
| H    | An API token request occurs. If this succeed, the session will also be renewed. | 3 | Request API token |
| I    | An application server request is made for some kind of operation | 5 | Application server pattern |
| J    | Application server response is handled in a manner appropriate the nature of the request (e.g. a ticket number is displayed on the current page). |  |  |
| K    | Error from application server response handled appropriately. (e.g. the error is displayed under the submit button) |
| L    | App re-routes to login page. |
| M    | User fillos out username + password and clicks "log in" |
| N    | Login request is sent to auth server | 3 | Login |
| O    | Error message is displayed on login page | |

==== Logout pattern ====

The following diagram depicts what happens when a user logs out of the app.

{{ :it:internal:ticketweb:Logout.svg |}}

^ Step ^ Description ^ Component connection ^ Back end Operation ^
| A    | User clicks the "logout" button |
| B    | Session delete request is sent to the auth server | 3 | Delete session |
| C    | Current Route is reloaded. As part of the reloading an attempt to fetch an API token will be made, and a 401 status code will be returned. | 3 | Request API token |
| D    | Page is re-routed to the login page |



