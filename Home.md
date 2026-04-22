
# Ticketweb system design

The ticket web system has two primary parts:

  * The authorization system
  * The set of applications

The following is a diagram of how the parts interrelate.
<img width="736" height="523" alt="System overview (1)" src="https://github.com/user-attachments/assets/f8e1b90e-66bb-4e46-8b42-48150d954f97" />





The connections between the components in the diagram are of different types. The following table summarizes these types:

| Component connection \# | Connection type |
| :--- | :--- |
| 1 | LDAP |
| 2 | DB |
| 3 | HTTP |
| 4 | HTTP |
| 5 | HTTP |
| 6 | File system |
| 7 | HTTP |
| 8 | HTTP |
| 9 | Unspecified |
| 10 | HTTP |
| 11 | HTTP |

The web server always does one of three things, depending on the connection between it and the web browser:

  * Reverse proxies the authentication server and the application servers
  * Serves static JSON data
  * Serves static web page data (i.e., HTML/CSS/Javascript)

The following specifies the function of the web server for each of the connections between it and the web browser.

| Connection \# | Web server function |
| :--- | :--- |
| 3 | Reverse proxies |
| 5 | Reverse proxies |
| 7 | Serves static JSON data |
| 8 | Serves static web page data |

We can divide all operations in the system into two distinct categories:

  * Back end
  * Front end

## Back end operations

A back end operation is an operation that is performed by either the auth system or an application server.

### Auth System operations

The auth system is a Python module that serves as the basis of a stand-alone web service. The auth system is capable of three HTTP operations and one operation which can be employed by the OS.

| Operation | Type | Intended employer |
| :--- | :--- | :--- |
| Request API token (i.e., a JWT token for use with the application server) | HTTP | Web browser (through proxy) |
| Delete session | HTTP | Web browser (through proxy) |
| Fetch RSA Public Key | HTTP | Application server |
| Prune sessions | Invocation of module function by OS | OS |

The operations intended for use by the browser will all be proxied by the web server. However, all of the HTTP operations have a URL path. In the case of the first three operations (*Request API token*, and *Delete session*), the URL paths are needed by the web server in order for it to proxy. We cannot say, at this point, what external URL paths will be presented to the browser, because those can vary depending on how each application server is designed. The URL path of the *Fetch RSA Public Key* operation is needed by the application servers.

Also, the port numbers which the token server and the different application servers will listen on are deployment decisions.

The following table lists the URL paths and the request types of the HTTP operations.

| Operation | URL path | HTTP Request type |
| :--- | :--- | :--- |
| Request API token | `/session/<application name>` | GET |
| Delete session | `/session/<application name>` | DELETE |
| Fetch RSA public key | `/pubkeys/<application name>` | GET |

### Login

In production one now logs in using Azure login portal. When one goes to a web page associated with one of the apps, the front end of the app will ask the authentication server for an application token. If no token is received,the front end will save some security information in session storage, and redirect to the azure login portal, with it's URL given as the "redirect" parameter. When the user logs in, the portal redirects back to the originating page, with new security information, which is tested against the information in session storage, and is then used to acquire a JWT token from microsoft. The front end will then ask the authorization server for an authentication token again. Even though no session will be registered at this time, the JWT token will be used to establish one. (The authorization server will verify JWT token by fetching a public key from Microsoft.) From then on the existence of the session key will be used to establish both authentication and authorization.

A mock portal is also available for use in development.

| Step | Description | Component connection |
| :--- | :--- | :--- |
| A | Browser sends a login request to the session auth server. The login request is always a POST operation. The credentials are in the body of the request, in JSON form. | 3 |
| B | Using a service account, the user distinguished name matching with the credentials is looked up using the Queen's AD LDAP database. | 1 |
| C | The credentials are validated | 1 |
| D | New session is created in the session DB, with a randomly-generated session ID | 2 |
| E | Auth server responds with status code 200 and a session cookie (the value of which will be the session id) included in the response header | 3 |
| F | Auth server responds with status code 401 | 3 |
| G | Auth server responds with status code 400 | 3 |

### Request API token

This operation begins with an HTTP GET request from the browser to the auth server. This will only succeed if the browser includes a valid session cookie in the request headers.

| Step | Description | Component connection |
| :--- | :--- | :--- |
| A | Browser sends an API token request to the session auth server. | 3 |
| B | Auth server acquires, from the session storage DB, the LDAP user distinguished name corresponding with the session id. | 2 |
| C | Auth server generates a JWT token with the LDAP user distinguished name acquired in step B as its claim. The lifetime of the token will be approximately five minutes. | |
| D | The session in the session storage DB is updated to have its expiry renewed (typically two weeks from present). | 2 |
| E | The auth server sends an HTTP response back to the web browser with a renewed session cookie. The body is the JWT token. Status code 200. | 3 |
| F | No body returned. Status code 401. | 3 |

### Delete session

| Step | Description | Component connection |
| :--- | :--- | :--- |
| A | Auth server receives session delete request in the form of an HTTP DELETE request. | 3 |
| B | Delete all sessions matching the id of the value of the cookie in the request. | 2 |
| C | Respond with status code 200. The response includes a blank session cookie with a past expiry date. | 3 |

### Fetch RSA Public Key

| Step | Description | Component connection |
| :--- | :--- | :--- |
| A | Application server sends GET request for public key | 4 |
| B | Token server responds with the requested public key as the response body. Status code 200. | 4 |

### Prune sessions

This operation removes expired session data from the session DB. Run periodically via the OS:

```bash
<path to python executable>/python -c "from token_server import sessions; sessions.prune_old_sessions()"
```

If using a virtual environment:

```bash
<path to python venv>/bin/python -c "from token_server import sessions; sessions.prune_old_sessions()"
```

### The application Server operation pattern

| Step | Description | Component connection | Auth Server Operation |
| :--- | :--- | :--- | :--- |
| A | Browser sends HTTP request with "Authorization: Bearer \<API token\>" header. | 5 | |
| B | Application server fetches public key. | 4 | Fetch RSA Public Key |
| C | Application server validates the token and extracts the LDAP DN claim. | | |
| D | Application server validates the request body against shared data (connection 6). | | |
| E | Application server performs requested operation (e.g., RT ticket system). | 9 | |
| F | Application server responds with 4xx or 500 on error. | 5 | |
| G | Application server responds with 2xx and data on success. | 5 | |
| H | Application server responds with 4xx or 500 status code | 5 | |
| I | Application server responds with 401 status code | 5 | |

## Front end operations

### Basic usage pattern

| Step | Description | Component connection | Back end Operation |
| :--- | :--- | :--- | :--- |
| A | User navigates to web page | | |
| B | Browser fetches front end app | 8 | |
| C | Front end app fetches shared static data. | 7 | |
| D | Application token request occurs via page-routing system. | 3 | Request API token |
| E | Session application data loaded from app server using token. | 5 | Application server pattern |
| F | Front end app routes to intended page | | |
| G | User initiates an action (e.g., submit form). | | |
| H | API token request occurs (session renewal). | 3 | Request API token |
| I | Application server request made for operation. | 5 | Application server pattern |
| J | Application server response is handled (e.g., display ticket number). | | |
| K | Error from application server handled appropriately. | | |
| L | App re-routes to login page (if unauthorized). | | |
| M | User fills out credentials and clicks "log in". | | |
| N | Login request sent to auth server. | 3 | Login |
| O | Error message displayed on login page. | | |

### Logout pattern

| Step | Description | Component connection | Back end Operation |
| :--- | :--- | :--- | :--- |
| A | User clicks the "logout" button | | |
| B | Session delete request sent to auth server | 3 | Delete session |
| C | Current Route reloaded; attempt to fetch API token fails (401). | 3 | Request API token |
| D | Page re-routed to the login page | | |