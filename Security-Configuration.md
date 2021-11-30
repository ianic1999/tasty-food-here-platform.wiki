Our application is secured. It has both authentication and authorization.
There are public endpoints, such as `GET /api/menu_items`, private endpoints
that can be reached by any authenticated user, such as 'POST /api/orders', and
endpoints that can be reached only by the admin 'POST api/menu_items'.

We use **JSON Web Tokens** (JWT) for authentication.

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

For adding security to our application, a dependency must be added in pom.xml file:

`<dependency>`<br>
            `<groupId>org.springframework.boot</groupId>`<br>
            `<artifactId>spring-boot-starter-security</artifactId>`<br>
`</dependency>`<br>

This is enough for securing all endpoints.

Next, we can configure the security using a `@Configuration` class. It can be found at `src/main/java/com/example/tfhbackend/config/WebSecurityConfiguration.java`

All secured endpoints must be reached by a request containing **Authorization** header, and the value of the header must be of the form: `Bearer <token>`.
When this is not obeyed, a 401 (Unauthorized) response will be returned to the user.

User can login using `/api/auth/login` endpoint.

The login flow is shown in the figure below:

![Login Flow Diagram](https://github.com/ianic1999/tasty-food-here-platform/blob/develop/diagrams/Login%20flow.png)

Also, the application supports refresh token functionality. When a token expires, it can be refreshed using a refresh token, returned with the JWT token
during the authentication.

A registered user can login only when his account is confirmed by the admin.
