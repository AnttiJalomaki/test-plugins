# SDK examples and clients

## Go SDK support and API authentication

### Go SDK version support

The Go SDK maintains only v3 after breaking security updates. The last v2 release is `v2.2.8`, and the last v0/v1 release is `v0.3.5`. The SDK README lists Go 1.24 and 1.25 as supported, and the standalone OIDC library README lists Go 1.25 and 1.26. [Go SDK versions](https://github.com/zitadel/zitadel-go#versions) · [OIDC Go versions](https://github.com/zitadel/oidc#supported-go-versions)

### Go SDK API authentication

Install `github.com/zitadel/zitadel-go/v3` and construct the API client with `client.New(ctx, zitadel.New(issuer), client.WithAuth(auth))`. For a service-account key JSON, use `client.DefaultServiceUserAuthentication(keyPath, oidc.ScopeOpenID, client.ScopeZitadelAPI())`. For client credentials, use `client.PasswordAuthentication(clientID, secret, oidc.ScopeOpenID, client.ScopeZitadelAPI())`. For a PAT, pass `client.PAT(token)` as `auth`. [Go SDK API examples](https://github.com/zitadel/zitadel-go#accessing-apis)

```go
package example

import (
    "context"

    "github.com/zitadel/oidc/v3/pkg/oidc"
    "github.com/zitadel/zitadel-go/v3/pkg/client"
    "github.com/zitadel/zitadel-go/v3/pkg/client/zitadel/management"
    "github.com/zitadel/zitadel-go/v3/pkg/zitadel"
)

func myOrg(ctx context.Context, issuer, keyPath string) (*management.GetMyOrgResponse, error) {
    auth := client.DefaultServiceUserAuthentication(keyPath, oidc.ScopeOpenID, client.ScopeZitadelAPI())
    api, err := client.New(ctx, zitadel.New(issuer), client.WithAuth(auth))
    if err != nil {
        return nil, err
    }
    return api.ManagementService().GetMyOrg(ctx, &management.GetMyOrgRequest{})
}
```

## Management client packages and request models

### Management client packages and versioning

The Java, Node.js, PHP, Python, and Ruby clients target server-side v2 management APIs. Match the management client's major version to the server's major version. The Java 11+ artifact is `io.github.zitadel:client` with documented version `4.0.0-beta-1`. The PHP example installs with `composer require zitadel/client:"^4.0.0-beta1"`. The Python 3.9+ and Ruby 3.1+ examples use `pip install --pre zitadel-client` and `gem install zitadel-client --pre`. [Java](https://github.com/zitadel/client-java) · [PHP](https://github.com/zitadel/client-php) · [Python](https://github.com/zitadel/client-python) · [Ruby](https://github.com/zitadel/client-ruby)

### Node.js management client registry and request shape

On Node.js 20+, set `@zitadel:registry=https://npm.pkg.github.com` in the project’s `.npmrc` and install `@zitadel/zitadel-node`. Await the `Zitadel` factory and pass the body under the generated `userServiceAddHumanUserRequest` argument key. [Node.js package](https://github.com/zitadel/zitadel-node/pkgs/npm/zitadel-node)

```ts
const client = await Zitadel.withAccessToken(issuer, token);
const user = await client.users.addHumanUser({
  userServiceAddHumanUserRequest: {
    username: "alex",
    profile: { givenName: "Alex", familyName: "Reader" },
    email: { email: "alex@example.com" },
  },
});
```

### Python and Ruby user request models

Both clients expose `users.add_human_user(request)` and take a PAT via `with_access_token(issuer, token)`. In Python, import `Zitadel` from `zitadel_client` and the generated models from `zitadel_client.models`. Use `UserServiceAddHumanUserRequest(profile=UserServiceSetHumanProfile(givenName="Alex", familyName="Reader"), email=UserServiceSetHumanEmail(email="alex@example.com"), username="alex")`. In Ruby, `require 'zitadel-client'`, use the `Zitadel::Client::Zitadel` factory, and use the `Zitadel::Client` request models with `given_name:` and `family_name:`. [Python client](https://github.com/zitadel/client-python) · [Ruby client](https://github.com/zitadel/client-ruby)

## Auth.js Web PKCE examples

### Auth.js example credentials for Web PKCE

In the Next.js and Astro examples, register a **Web** app with **PKCE**, use the instance origin in `ZITADEL_DOMAIN` and the application ID in `ZITADEL_CLIENT_ID`, and supply a locally generated random string for the Auth.js configuration value `ZITADEL_CLIENT_SECRET`. Both examples register `/api/auth/callback/zitadel` and `/api/auth/logout/callback` on the application origin. [Next.js example](https://github.com/zitadel/example-auth-nextjs) · [Astro example](https://github.com/zitadel/example-auth-astro)

## Go OIDC library and local test provider

### Standalone OIDC test provider

Run the OIDC library's example provider and client in separate terminals, then open `http://localhost:9999/login` and sign in as `test-user@localhost` with the fixture password `verysecure`. The provider accepts `PORT`, a comma-separated `REDIRECT_URI` allowlist, and `USERS_FILE`, a path to a JSON object keyed by user ID with fields such as `ID`, `Username`, and `Password`. The `example/server/dynamic` variant derives the issuer from the host and uses hostname-suffixed usernames, for example `test-user@oidc.local`. [Example configuration](https://github.com/zitadel/oidc#server-configuration)

```sh
go run github.com/zitadel/oidc/v3/example/server

CLIENT_ID=web CLIENT_SECRET=secret ISSUER=http://localhost:9998/ \
  SCOPES="openid profile" PORT=9999 go run github.com/zitadel/oidc/v3/example/client/app
```

### Go OIDC library capabilities and instrumentation

`github.com/zitadel/oidc/v3` exposes the provider in `pkg/op`, the relying party in `pkg/client/rp`, and resource-server support in `pkg/client/rs`. Device authorization and token exchange are available on both the relying-party and provider sides. Implicit flow and back-channel logout support are limited to the provider. Build with `-tags=no_otel` to disable the default OpenTelemetry instrumentation. [OIDC library](https://github.com/zitadel/oidc#features) · [Build tags](https://github.com/zitadel/oidc#build-tags)

## Generated clients and Terraform

### Generating a management gRPC client

Use Buf to generate clients from a tagged server checkout. For Ruby, list the gRPC stub and protobuf message plugins together in `buf.gen.yaml`, then set the Git tag in the command to the server release you target.

```yaml
version: v1
plugins:
  - plugin: buf.build/grpc/ruby
    out: gen
  - plugin: buf.build/protocolbuffers/ruby
    out: gen
```

```sh
buf generate 'https://github.com/zitadel/zitadel#format=git,tag=v2.23.1'
```

### Terraform provider setup

Use the Terraform Registry source `zitadel/zitadel` and provision an authorized service user before applying configurations. The provider supports importing existing resources into Terraform state. [Provider setup](https://zitadel.com/docs/guides/manage/terraform-provider)
