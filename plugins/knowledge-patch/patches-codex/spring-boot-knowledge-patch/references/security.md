# Security

## Authorization and authentication API migration

### Security module moves

**4.0.0-framework-7:** Spring Authorization Server and the Kerberos extension are now part of Spring Security. Add `spring-security-access` if your application still uses `AccessDecisionManager` or `AccessDecisionVoter`. [Security modules](https://docs.spring.io/spring-security/reference/whats-new.html#_modules)

### Authorization API migration

**4.0.0-framework-7:** Implement `AuthorizationManager.authorize` in place of `check`. Use `PathPatternRequestMatcher` in place of the removed `MvcRequestMatcher` and `AntPathRequestMatcher`.

### Multiple authentication factors

**4.0.0-framework-7:** Require multiple authorities with `AllAuthoritiesAuthorizationManager` or its reactive counterpart, `AllAuthoritiesReactiveAuthorizationManager`. In servlet MFA configurations, `DelegatingMissingAuthorityAccessDeniedHandler` can route a missing authority to its corresponding authentication mechanism. [Multi-factor authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/mfa.html)

### SPA CSRF configuration

**4.0.0-framework-7:** Configure servlet CSRF handling for a single-page application with `http.csrf(csrf -> csrf.spa());`.

### Relative login redirects

**4.0.0-framework-7:** `LoginUrlAuthenticationEntryPoint` favors relative redirects by default. Check login redirect assertions and callers that expect an absolute `Location`.

### WebAuthn persistence and customization

**3.5.0:** WebAuthn now offers JDBC persistence for passkeys. The `webAuthn` DSL accepts a custom `messageConverter`, and you can supply a custom `PublicKeyCredentialCreationOptionsRepository`. [Passkey persistence configuration](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/passkeys.html#passkeys-configuration-persistence)

## OAuth 2 clients and authorization servers

### OAuth 2 client auto-configuration

**3.5.0:** OAuth 2 client beans can now be auto-configured outside web apps. `OAuth2ClientAutoConfiguration` applies outside reactive web apps and `ReactiveOAuth2ClientAutoConfiguration` outside servlet web apps, with web security in the separate `OAuth2ClientWebSecurityAutoConfiguration` and `ReactiveOAuth2ClientWebSecurityAutoConfiguration` classes.

### OAuth 2 properties with a custom client registration repository

**2026-10-spring-projects-spring-boot-release-notes:** Boot makes `OAuth2ClientProperties` available when you provide a `ClientRegistrationRepository` bean, so the custom repository can consume Boot's bound client settings.

### PKCE for confidential clients

**3.5.0:** Set `requireProofKey` to `true` in a confidential client’s `ClientRegistration.clientSettings` to enable PKCE in servlet and reactive applications. [Client registration settings](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/client/core.html#oauth2Client-client-registration-requireProofKey)

### OAuth 2 service client registration

**4.0.0-framework-7:** Set `@ClientRegistrationId` on an HTTP service interface to select the OAuth 2 registration for its methods. [HTTP service client OAuth 2 integration](https://docs.spring.io/spring-security/reference/features/integrations/rest/http-service-client.html)

### Authorization server PKCE default

**4.0.0-framework-7:** PKCE is enabled by default in Spring Security's OAuth 2 Authorization Server. The authorization server also supports the OAuth 2.0 Dynamic Registration Protocol.

## JWT resource servers and keys

### Nimbus JWT key configuration

**4.0.0-framework-7:** `NimbusJwtDecoder` accepts a custom Nimbus JWK source. `NimbusJwtEncoder` can be built with an EC or RSA key pair or a secret key.

### JWT decoding with a configured JWK set URI

**2026-10-spring-projects-spring-boot-release-notes:** When `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` is configured, an empty `spring.security.oauth2.resourceserver.jwt.issuer-uri` no longer causes JWT rejection.

### JWT authority claim delimiter

**2026-10-spring-projects-spring-boot-release-notes:** `spring.security.oauth2.resourceserver.jwt.authorities-claim-delimiter` now applies even when `authorities-claim-name` is omitted. For example, split a comma-delimited default authority claim with this setting.

```properties
spring.security.oauth2.resourceserver.jwt.authorities-claim-delimiter=,
```

### JWT authority claim expressions

**4.1.0:** Set `spring.security.oauth2.resourceserver.jwt.authorities-claim-expressions` to one or more SpEL expressions in servlet or reactive applications, in place of the `authorities-claim-name` and `authorities-claim-delimiter` settings under the same prefix. Set `spring.security.oauth2.resourceserver.jwt.authority-prefix` to override the default `SCOPE_` mapping prefix.

### Servlet resource server startup with both token configurations

**2026-11-spring-projects-spring-boot-release-notes:** In 4.1.3, a servlet application can start with both JWT and opaque-token resource server properties configured. [Resource server startup fix](https://github.com/spring-projects/spring-boot/pull/52311)

## SAML metadata and logout

### SAML 2 migration

**4.0.0-framework-7:** Upgrade to OpenSAML 5 and use `AssertingPartyMetadata` in place of APIs based on `AssertingPartyDetails`. `Saml2AuthenticationTokenConverter` no longer accepts GET requests. A JDBC-backed `AssertingPartyMetadataRepository` is available, and single logout now returns a `LogoutResponse` even when validation fails.

### SAML service provider metadata without a logout binding

**2026-11-spring-projects-spring-boot-release-notes:** Boot 4.0.10, 4.1.3, and 4.2.0 can generate SAML 2 service provider metadata when the single logout binding is omitted. [SAML metadata fix](https://github.com/spring-projects/spring-boot/issues/52775)

## TLS, certificates, and mail

### Mail server hostname verification

**4.0.7:** Mail auto-configuration now enables SSL hostname verification. Use a mail server hostname that matches the server certificate. [CVE-2026-40992](https://spring.io/security/cve-2026-40992)

### SSL bundle cipher and protocol settings

**2026-11-spring-projects-spring-boot-release-notes:** Boot 4.0.10 and 4.1.3 apply the configured SSL bundle ciphers and enabled protocols to RabbitMQ and Kafka clients and to the auto-configured `JavaMailSender`. [RabbitMQ](https://github.com/spring-projects/spring-boot/issues/52414) · [Kafka](https://github.com/spring-projects/spring-boot/pull/52322) · [Mail](https://github.com/spring-projects/spring-boot/pull/52307)

### Tomcat TLS host customization

**2026-10-spring-projects-spring-boot-release-notes:** Tomcat retains SSL host configuration customizations during initialization and when SSL bundles reload.
