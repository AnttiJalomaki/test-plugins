# Security, Servers, and Validation

## Security schemes and device authorization (3.2.0)

OAuth 2.0 Device Authorization uses `flows.deviceAuthorization` with
`deviceAuthorizationUrl` and `tokenUrl`. Security Scheme Objects also accept
`oauth2MetadataUrl` and `deprecated`, and a Security Requirement Object can use
a scheme URI as its key.

```yaml
type: oauth2
oauth2MetadataUrl: https://auth.example.com/.well-known/oauth-authorization-server
flows:
  deviceAuthorization:
    deviceAuthorizationUrl: https://auth.example.com/device
    tokenUrl: https://auth.example.com/token
    scopes: {}
```

## Server names and URL templates (3.2.0)

Server Objects accept a `name`. Keep query strings and fragments out of `url`
and use each template variable once per URL.

```yaml
servers:
  - name: production
    url: https://{region}.example.com
    variables: {region: {default: eu}}
```

## Discriminator fallbacks (3.2.0)

`discriminator.defaultMapping` selects a fallback schema when the discriminator
property is missing or its value is unrecognized. The discriminator can also
omit `propertyName`.

```yaml
oneOf:
  - $ref: '#/components/schemas/Known'
  - $ref: '#/components/schemas/Unknown'
discriminator:
  propertyName: kind
  defaultMapping: '#/components/schemas/Unknown'
```
