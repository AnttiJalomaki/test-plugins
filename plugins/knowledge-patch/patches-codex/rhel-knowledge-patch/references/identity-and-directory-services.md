# Identity and Directory Services

## Authentication profiles and configuration ownership

### authselect configuration ownership (10.0)

`authselect-libs` owns `/etc/nsswitch.conf` and the shared PAM profiles, and PAM requires `authselect`. On a managed system, the next `authselect` call can overwrite manual edits without a force flag, so move site changes into a custom profile or run `authselect opt-out`.

### Local authselect profile and SSSD files provider removal (10.0)

New installations default to `local`, and upgrades migrate `minimal` to `local`. The SSSD `files` provider and the `with-files-domain` and `with-files-access-provider` profile features were removed. Use the SSSD proxy provider for local accounts that require SSSD-managed authentication or session recording.

### GDM credential selection (Technology Preview) (10.2)

Run `authselect enable-feature with-switchable-auth` on a supported profile and configure SSSD so users can choose external identity providers, FIDO2 passkeys, or smart cards at the GDM login screen.

## SSSD identity lookups and configuration migration

### SSSD LDAP and service configuration defaults (10.0)

`ldap_id_use_start_tls` now defaults to `true` for identity lookups using `ldap://`. Match `sssd.conf` ownership to the configured service user. For the default `root` service user, use `root:sssd` ownership and mode `0640` on manually provisioned configuration.

### SSSD password changes after grace logins (10.0)

Set `ldap_pwmodify_mode = exop_force` in the `[domain/…]` section of `sssd.conf` to let SSSD attempt a password change after all LDAP grace logins are exhausted.

### SSSD SSH host-key and AD configuration migration (10.0)

Use `sss_ssh_knownhosts` with OpenSSH `KnownHostsCommand` in place of `sss_ssh_knownhostsproxy`. Remove `reconnection_retries` and `ad_allow_remote_domain_local_groups` from migrated SSSD configuration. AD and IdM domain enumeration and the `libsss_simpleifp` package were removed.

### SSSD RootDSE and smart cards (10.1)

Set `ldap_read_rootdse = authenticated` to defer RootDSE reads until LDAP authentication, or set `never` to suppress them. SSSD now searches all inserted PKCS #11 tokens for a matching smart-card authentication certificate.

### SSSD direct identity provider integration (Technology Preview) (10.2)

SSSD can retrieve users and groups directly from Keycloak or Entra ID and authenticate via the OAuth 2.0 Device Authorization Grant. See `sssd-idp(5)` for the provider settings.

## Active Directory renewal and trust compatibility

### Active Directory machine-password renewal (10.0)

SSSD's automatic renewal via `adcli` can fail in 10.0. Renew the machine password separately on affected hosts so that expiry does not break domain access. The age threshold is `ad_maximum_machine_account_password_age`, which defaults to 30 days.

### Host keytab renewal by unprivileged processes (10.1-update-2)

The `realmd` update in `RHBA-2025:21019` enables unprivileged callers to renew the host keytab when authorized by polkit.

### Active Directory trust versions (10.2)

IdM supports cross-forest trusts with domain controllers running Windows Server 2025 and drops support for establishing trusts with Windows Server 2012 R2.

## IdM migration and ID ranges

### IdM ID range repair (10.0)

Run `ipa-idrange-fix` to find users and groups outside local ID ranges and review proposed `ipa-local` ranges before applying them. The default excludes IDs below 1000.

### IdM ranges above the signed 32-bit limit (10.1)

IDs above 2,147,483,647 require giving up subordinate IDs, which is possible only before any have been allocated. Run `ipa config-mod --addattr ipaconfigstring=SubID:Disable`, remove existing subordinate ranges with `ipa idrange-del`, run `ipa-server-upgrade`, and add a local ID range with RID bases.

### IdM migration and certificate management (10.1)

`ipa-migrate` is fully supported for moving IdM deployment data, including hosts, HBAC, SUDO rules, and DNA ranges. `ipa-healthcheck` warns 28 days before user-provided HTTP, Directory Server, and PKINIT certificates expire, and IdM ACME now accepts ES256 for JSON Web Key validation.

### SSH public keys in IdM migrations (10.2)

Export and reapply SSH public keys for users and ID overrides separately from `ipa-migrate`. Use `ipa user-mod --sshpubkey` to restore keys on user entries.

## IdM certificates, hardware keys, and CA rotation

### IdM certificate retention and ACME (10.0)

New replicas default to RSNv3 random certificate serials and remove expired certificates after a 30-day retention period. IdM ACME is fully supported and installed on each CA, but requires deployment-wide enablement to serve requests and issues certificates valid for 90 days.

### IdM hardware-backed certificate authorities (10.0)

HSMs are fully supported for storing CA and KRA keys and certificates. Existing CA or KRA keys cannot be migrated into this configuration in place. Reinstall the component with the HSM token and PKCS #11 library specified through `--token-name` and `--token-library-path`.

### IdM CA certificate rotation (10.1)

`ipa-cacert-manage install` now accepts CA certificates with the same subject and different keys. Use the same nickname and trust flags for those CAs and include the Authority Key Identifier extension in each certificate.

### IdM CA trust refresh from a replica (10.2)

Run `ipa-certupdate --force-server ipa2.example.com` to refresh local CA trust using a specific IdM server when the default is unreachable.

## IdM password policies and delegated resets

### IdM external password reset accounts (10.2)

Manage LDAP system accounts with the `ipasysaccount` module and add them to a role with `iparole` to delegate password reset privileges. An authorized external reset does not flag the password for a change at the next login.

### IdM password character credits (10.2)

IdM password policies accept `--dcredit`, `--ucredit`, `--lcredit`, and `--ocredit` in place of `--minclasses`, with negative values requiring a minimum count and positive values crediting the minimum length. For example, `ipa pwpolicy-mod --dcredit=-1` requires one digit in the global policy.

## Encrypted DNS in IdM and SSSD

### IdM integrated DNS and encrypted DNS (10.0)

Integrated IdM DNS has installation problems involving `ipa-server-dns` and `bind-dyndb-ldap`, and DNSSEC does not work correctly in 10.0. Where available, the DoT Technology Preview uses `ipa-server-encrypted-dns` and `ipa-client-encrypted-dns` with `--dns-over-tls`. Use `--dns-policy=enforced` to require encrypted DNS, since `relaxed` is the default and permits plaintext fallback.

### IdM encrypted DNS automation (10.1)

The `ansible-freeipa` Technology Preview adds `ipaserver_dns_over_tls` and `ipareplica_dns_over_tls`, along with `dot_forwarder`, `dns_over_tls_key`, `dns_over_tls_cert`, and `dns_policy`. In an existing deployment, `ipa-dns-install` can reconfigure integrated DNS for DoT, and integrated DNSSEC zone signing is again available as a Technology Preview.

### SSSD dynamic DNS over TLS (10.0)

Install `nsupdate` from `bind9.18-utils` and enable `dyndns_dns_over_tls` in the SSSD domain configuration. Use `dyndns_tls_ca_cert`, `dyndns_tls_cert`, and `dyndns_tls_key` to supply custom trust and client credentials.

## IdM automation and Kerberos PKINIT

### ansible-freeipa defaults and bulk sudo rules (10.0)

Set shared module defaults under `module_defaults` → `group/freeipa.ansible_freeipa.modules`. In an `ipasudorule` task, use `sudorules` with a list of entries keyed by each rule's `name` to manage multiple rules in one task.

### Ansible collection names for IdM (10.1-update-2)

With `ansible-freeipa` 1.15.1, the RPM’s `freeipa.ansible_freeipa` collection can run playbooks that reference the `redhat.rhel_idm` namespace and collection name.

### Kerberos PKINIT migration (10.0)

The RSA PKINIT mechanism was removed, so `kinit -X flag_RSA_PROTOCOL` has no effect. To select ECDH for PKINIT in `krb5.conf`, set `pkinit_dh_min_bits = P-256`, `P-384`, or `P-521`.

## Directory Server storage and password hashing

### Directory Server LMDB migration (10.0)

New `389-ds-base` instances require LMDB. Migrate existing BDB instances by exporting and importing LDIF into a new LMDB instance or by replication. Configure the map size in bytes with `nsslapd-mdb-max-size` under `cn=mdb,cn=config,cn=ldbm database,cn=plugins,cn=config`.

### Directory Server password hashing settings (10.0)

PBKDF2 storage schemes now default to 100,000 iterations. Use `dsconf <instance> plugin pwstorage-scheme pbkdf2-sha512 set-num-iterations 150000` to change the value for a scheme. Existing password hashes keep their prior work factor until the passwords are updated.

## Directory Server logging and configuration

### Directory Server log buffering (10.0)

`nsslapd-errorlog-logbuffering` controls error log buffering and is disabled by default. `nsslapd-auditlog-logbuffering` controls both the audit and audit failure logs and is enabled by default.

### Directory Server log and DN output (10.1)

Use `dsconf INSTANCE logging access set log-format json` or `dsconf INSTANCE logging error set log-format json` to switch logs to JSON, which rotates the current file. Use `dsidm INSTANCE -b dc=example,dc=com role list --full-dn` to get complete DNs when listing roles.

### Directory Server removed settings (10.1)

The server-wide referral startup mode and `nsslapd-subtree-rename-switch` were removed. Referrals for DNs outside local suffixes continue to work, and an access control instruction can restrict moves between subtrees.

## Directory Server uniqueness, groups, and certificates

### Directory Server uniqueness rules (10.1)

Set an excluded subtree DN with `dsconf INSTANCE plugin attr-uniq set NAME --exclude-subtree DN`. To override attribute matching for uniqueness checks, set `uniqueness-attribute-name: cn:caseIgnoreMatch:` in the plugin configuration.

### Directory Server dynamic groups (10.2)

Set `nsslapd-dynamic-lists-enabled: on` under `cn=config,cn=ldbm database,cn=plugins,cn=config` to enable dynamic membership. By default, `groupOfURLs` entries use LDAP searches in `memberUrl` to populate `member`.

### Directory Server MemberOf group scope (10.2)

Set the multi-valued attributes `memberOfSpecificGroupFilter`, `memberOfExcludeSpecificGroupFilter`, and `memberOfSpecificGroupOC` under `cn=MemberOf Plugin,cn=plugins,cn=config` to select the groups to process by filter and object class. On LMDB backends, Directory Server now ignores `memberOfDeferredUpdate`.

### Directory Server live TLS certificate refresh (10.2)

After deploying renewed certificates, run `dsconf <instance> config refresh-certs` to activate them for new TLS connections. Existing connections are generally kept open, but clients may close them if the CA changed.

## Samba configuration and transports

### Samba 4.22 configuration migration (10.1)

Use `client netlogon ping protocol` to select TCP LDAP or LDAPS for DC discovery where UDP CLDAP is blocked. Remove `cldap port`, `nmbd_proxy_logon`, and `fruit:posix_rename` from migrated configurations and validate them with `testparm`.

### Samba SMB3 defaults and transports (10.2)

Samba 4.23 enables SMB3 UNIX Extensions by default. Its experimental QUIC transport is configured through `client smb transports` and `server smb transports`.
