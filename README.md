# JWT Authentication Example (Spring Boot + Spring Security)

A minimal Spring Boot service showing stateless JWT authentication with Spring Security: log in with a username/password, get a signed JWT back, and use it to access protected endpoints.

## Why this idea

This is a reference example I built to learn and demonstrate the JWT authentication pattern in Spring Security — stateless sessions, a login endpoint, and a custom filter that validates the bearer token on every request. It's intentionally small and self-contained so the authentication flow itself stays easy to follow, rather than being buried in a larger application.

## How it works

- **`SecurityConfig`** sets `SessionCreationPolicy.STATELESS` (no server-side session), permits `/login` for everyone, and requires authentication on every other endpoint. It registers `JwtAuthenticationFilter` before Spring Security's default `UsernamePasswordAuthenticationFilter`.
- **`AuthController`** exposes `POST /login`, which delegates to Spring's `AuthenticationManager` (backed by `CustomUserDetailsService` and `BCryptPasswordEncoder`) to verify credentials, then calls `JwtProvider.generate()` to issue a token.
- **`JwtProvider`** uses the `io.jsonwebtoken` (JJWT) library to sign tokens with an HMAC-SHA key, set a 1-hour expiration, and parse/validate tokens on incoming requests.
- **`JwtAuthenticationFilter`** runs once per request: it reads the `Authorization: Bearer <token>` header, validates the token, loads the user via `UserDetailsService`, and populates `SecurityContextHolder` so downstream code sees an authenticated principal.
- **`GET /hello`** is a protected endpoint that just echoes back the authenticated username and granted authorities, useful for confirming the whole chain works end to end.

## Running it

```bash
./mvnw spring-boot:run
```

Then:
```bash
curl -X POST localhost:8080/login -H "Content-Type: application/json" -d '{"username":"...","password":"..."}'
curl localhost:8080/hello -H "Authorization: Bearer <token-from-login>"
```
