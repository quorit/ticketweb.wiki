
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

Ignoring the Microsoft Portal, we can divide all operations in the system into two distinct categories:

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
| Fetch Application Token Signing Key Key | HTTP | Application server |
| Prune sessions | Invocation of module function by OS | OS |

The operations intended for use by the browser will all be proxied by the web server. However, all of the HTTP operations have a URL path. In the case of the first three operations (*Request API token*, and *Delete session*), external URL paths (relative to a URL root path) are needed by the web server in order for it to proxy. The URL path of the *Fetch RSA Public Key* operation is needed by the application servers.

Also, the port numbers which the token server and the different application servers will listen on are deployment decisions.

The following table lists the URL paths and the request types of the HTTP operations.

| Operation | URL path | HTTP Request type |
| :--- | :--- | :--- |
| Request API token | `/session/<application name>` | GET |
| Delete session | `/session/<application name>` | DELETE |
| Fetch RSA public key | `/pubkeys/<application name>` | GET |

#### Request API token

This operation begins with an HTTP GET request from the browser to the auth server. This will only succeed under if either of the following conditions holds:

* the browser includes a valid session cookie in the request headers.
* The browser passes a valid JWT token as a paramater in the request. When the browser returns from the login portal, information in URL paramaters, as well as stored session data should be sufficient for the front end to retrieve a JWT token from Microsoft. The presence of one such JWT token is how a login session is initialized in the first place.

<img width="611" height="751" alt="App_token_request drawio" src="https://github.com/user-attachments/assets/ff287b99-613a-45e3-8c89-87033595308f" />


| Step | Description | Component connection |
| :--- | :--- | :--- |
| A | Browser sends an API token request to the session auth server. | 3 |
| B | The session in the session storage DB is updated to have its expiry renewed (typically two weeks from present). | 2 |
| C | Auth server generates an application JWT token with payload data from it's session storage for its claims. The lifetime of the token will be approximately five minutes. | 2 |
| D | The auth server sends an HTTP response back to the web browser with a new or renewed session cookie. The body is a new JWT application token. Status code 200. | 3 |
| E | No body returned. Status code 401. Front end is expected to redirect to login portal | 10 |
| F | Fetch signing key from Microsoft | 11 |
| G | New session data is created in the session DB. Session data is based on the payload of the JWT token in the URL. | 2 |

#### Delete session

<img width="406" height="286" alt="delete drawio" src="https://github.com/user-attachments/assets/3fe3e891-8aeb-4be6-8e21-c63e40f19478" />

| Step | Description | Component connection |
| :--- | :--- | :--- |
| A | Auth server receives session delete request in the form of an HTTP DELETE request. | 3 |
| B | Delete all sessions matching the id of the value of the cookie in the request. | 2 |
| C | Respond with status code 200. The response includes a blank session cookie with a past expiry date. Browser is expected to redirect to login portal. | 3 |

#### Fetch Application Token Signing Key

<img width="146" height="200" alt="fetch_pub_key" src="https://github.com/user-attachments/assets/d40e10d9-3abf-4331-9f33-8178ec415f2d" />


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

<img width="687" height="494" alt="app_server_request" src="https://github.com/user-attachments/assets/a6e29296-f91d-4d5d-8242-4746007dee54" />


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

<img width="649" height="874" alt="frontend_usual_ops" src="https://github.com/user-attachments/assets/db8fd025-c017-499b-b915-a73d2a60845f" />


| Step | Description | Component connection | Back end Operation |
| :--- | :--- | :--- | :--- |
| A | User navigates to web page | | |
| B | Browser fetches front end app | 8 | |
| C | Front end app fetches shared static data. | 7 | |
| D | Application token request occurs via page-routing system. | 3 | Request API token |
| E | Session application data loaded from app server using token payload. | 5 | Application server pattern |
| F | Front end app routes to intended page | | |
| G | User initiates an action (e.g., submit form). | | |
| H | API token request occurs (session renewal). | 3 | Request API token |
| I | Application server request made for operation. | 5 | Application server pattern |
| J | Application server response is handled (e.g., display ticket number). | | |
| K | Error from application server handled appropriately. | | |
| L | App re-routes to Microsoft login portal (if unauthorized). | | |
| M | User fills out credentials and clicks "log in". | | |
| N | Login portal redirects to application front end. | 3 | Login |
| O | Error message displayed on login page. | | |

### Logout pattern

<img width="146" height="452" alt="logout" src="https://github.com/user-attachments/assets/308b95d0-e59a-4ae5-81dc-0337385966c3" />


| Step | Description | Component connection | Back end Operation |
| :--- | :--- | :--- | :--- |
| A | User clicks the "logout" button | | |
| B | Session delete request sent to auth server | 3 | Delete session |
| C | Current Route reloaded; attempt to fetch API token fails (401). | 3 | Request API token |
| D | Page re-routed to the login page | | |