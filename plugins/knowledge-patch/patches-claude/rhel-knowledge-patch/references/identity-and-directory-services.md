# Identity and Directory Services

## Local authentication and SSSD

### authselect configuration ownership
Version boundary: Changed in 10.0

PAM requires `authselect`, and `authselect-libs` owns `/etc/nsswitch.conf` and the shared PAM profiles. On an authselect-managed system, the next authselect call overwrites manual edits without prompting. Use a custom profile for local changes and maintain it manually, or opt out with `authselect opt-out`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Local identities and the SSSD files provider
Version boundary: Changed in 10.0

`authselect` defaults to the `local` profile on new installations and migrates `minimal` to `local` on upgrade. The SSSD files provider and the `with-files-domain` and `with-files-access-provider` profile options were removed. If you relied on those options, configure SSSD with the proxy provider.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### SSSD service user and configuration ownership
Version boundary: Changed in 10.0

The SSSD systemd service defaults to running as `root` and drops root capabilities except in privileged helpers. `sssd.conf` must be owned by the configured service user. For the default service, the release notes recommend `root:sssd` ownership and `0640` permissions when creating the file manually or with Ansible.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### SSSD SSH known hosts
Version boundary: Changed in 10.0

`sss_ssh_knownhosts` replaces the removed `sss_ssh_knownhostsproxy` helper. Configure SSH’s `KnownHostsCommand` to call `sss_ssh_knownhosts` for host public keys stored in IdM or LDAP.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### StartTLS for SSSD identity lookups
Version boundary: Changed in 10.0

`ldap_id_use_start_tls` now defaults to `true`. SSSD requests StartTLS for identity lookups using an `ldap://` URI.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### SSSD RootDSE read policy
Version boundary: Added in 10.1

SSSD attempts an anonymous LDAP RootDSE read before authentication by default. Set `ldap_read_rootdse = authenticated` to defer the read until after successful user authentication, or `ldap_read_rootdse = never` to skip it entirely.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Generic identity providers in SSSD
Version boundary: Added in 10.2

As a Technology Preview, SSSD can read users and groups directly from Keycloak or Entra ID and authenticate users using the OAuth 2.0 Device Authorization Grant. See `sssd-idp(5)` for the provider configuration.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Authentication selection in GDM
Version boundary: Added in 10.2

As a Technology Preview, enable the `with-switchable-auth` feature in `authselect` and configure SSSD so users can choose external identity providers, FIDO2-compatible passkeys, or smart cards at the GDM login screen.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## IdM migration and Active Directory integration

### IdM-to-IdM migration
Version boundary: Changed in 10.1

The `ipa-migrate` command is fully supported for moving IdM data between IdM servers, including sudo and HBAC rules, DNA ranges, hosts, and services.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### SSH public keys in IdM migrations
Version boundary: unversioned, documented as of 2026-05-20

`ipa-migrate` omits SSH public keys attached to users and ID overrides. For user accounts, retrieve their keys on the source with `ipa user-find --all` or `ldapsearch` and re-add them with `ipa user-mod --sshpubkey` on the destination.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### IdM NIS server emulation
Version boundary: Removed in 10.2

IdM 4.13 removes NIS server emulation. The Schema Compatibility Tree plugin is deprecated and might be removed in a future major release.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### IdM Active Directory trust versions
Version boundary: Changed in 10.2

IdM can establish cross-forest trusts with Active Directory forests whose domain controllers run Windows Server 2025. Support for trusts with Windows Server 2012 R2 was removed.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### AD integration role domain section names
Version boundary: Added in 10.1

The `ad_integration` role defaults to the lowercase spelling of `ad_integration_realm` when naming the SSSD section. Set `ad_integration_sssd_realm_preserve_case: true` to retain the supplied case, and use `ad_integration_sssd_remove_duplicate_sections` to consolidate settings from duplicate sections into the selected section.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Package installation in the AD integration role
Version boundary: Added in 10.1

Set `ad_integration_manage_packages: false` when the required packages are already provisioned and the `ad_integration` role only needs to join the domain. The default `true` lets the role install those packages.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### IdM POSIX IDs above the default range
Version boundary: Added in 10.1

IdM can allocate user and group IDs above 2,147,483,647 for legacy environments, provided no subordinate IDs have been allocated. To use the higher range, disable subordinate IDs with `ipa config-mod --addattr ipaconfigstring=SubID:Disable`, remove existing subordinate ID ranges with `ipa idrange-del`, run `ipa-server-upgrade` on the IdM server, and add a local ID range with RID bases for SID generation.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## IdM certificate services, encrypted DNS, and password policy

### IdM certificate retention on new replicas
Version boundary: Changed in 10.0

New IdM replicas default to RSNv3 random serial numbers and automatically remove expired certificates. The default retention period is 30 days after expiration.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Hardware-backed IdM certification authorities
Version boundary: Changed in 10.0

Hardware security modules are fully supported for IdM certificate authorities and key recovery authorities. Use a supported HSM, its PKCS #11 library, and an available slot, token, and password. The installer takes `--token-name` and `--token-library-path`. An existing CA or KRA must be reinstalled to use HSM-backed keys.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### IdM CA certificates with the same subject
Version boundary: Changed in 10.1

`ipa-cacert-manage install` accepts CA certificates that have the same subject and different keys. The CAs must use the same nickname and trust flags, and each CA must have an Authority Key Identifier extension.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Encrypted DNS in Ansible-managed IdM deployments
Version boundary: Added in 10.1

DNS over TLS is a Technology Preview in the `freeipa.ansible_freeipa` collection. Enable it with `ipaserver_dns_over_tls` or `ipareplica_dns_over_tls` in the corresponding role. Set `dot_forwarder` for an upstream resolver and `dns_over_tls_key` and `dns_over_tls_cert` for certificates. Use `dns_policy: enforced` for encrypted-only DNS, since the default allows unencrypted fallback.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### IdM DNS over TLS from the command line
Version boundary: Added in 10.1

For this Technology Preview, install `ipa-server-encrypted-dns` on servers and replicas and `ipa-client-encrypted-dns` on clients. Use `--dns-over-tls` during installation, or pass the new DoT options to `ipa-dns-install` to reconfigure integrated DNS on an existing deployment.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### IdM external password reset agents
Version boundary: Added in 10.2

A dedicated LDAP-authenticated IdM system account can reset user passwords without setting the password-change-required flag. In Ansible, manage the account with `ipasysaccount` and assign it to a role with the necessary password-management privileges using `iparole`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### IdM password character credits
Version boundary: Added in 10.2

Use `--dcredit`, `--ucredit`, `--lcredit`, and `--ocredit` for digits, uppercase letters, lowercase letters, and other characters in IdM password policies. Negative values require that many characters of the class. Positive values credit the class toward minimum length. These options are mutually exclusive with `--minclasses`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Directory Server migration and administration

### Directory Server LMDB migration
Version boundary: Changed in 10.0

New `389-ds-base` instances use LMDB, and Berkeley DB is unsupported. Create a new LMDB instance and move existing BDB data using LDIF import or replication. Set the size limit in bytes with `nsslapd-mdb-max-size` under `cn=mdb,cn=config,cn=ldbm database,cn=plugins,cn=config`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Directory Server LMDB maximum size units
Version boundary: Changed in 10.2

`dscreate` and `dsconf backend config set --mdb-max-size` accept `k`, `m`, `g`, and `t` suffixes for `nsslapd-mdb-max-size` and round to the nearest page boundary.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Directory Server referral-only startup
Version boundary: Removed in 10.1

Directory Server can no longer start in referral mode. The `nsslapd-referralmode` and `nsslapd-referral` attributes can still be used to return referrals for DNs outside the server's suffixes.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Directory Server subtree rename restrictions
Version boundary: Removed in 10.1

The `nsslapd-subtree-rename-switch` setting was removed. Use an access control instruction (ACI) to restrict moving entries between subtrees.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Directory Server JSON logs
Version boundary: Added in 10.1

Directory Server can write its access and error logs as JSON. Changing the format rotates the current log.

```sh
dsconf localhost logging access set log-format json
dsconf localhost logging error set log-format json
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Deleting one Directory Server configuration value
Version boundary: unversioned, documented as of 2026-12-20

Deleting a single value with `ldapmodify` under `cn=config` can leave the value in place until restart. Use `dsconf INSTANCE config delete ATTRIBUTE=VALUE` to remove it without restarting.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Refreshing Directory Server TLS certificates online
Version boundary: Added in 10.2

After deploying certificates, run `dsconf localhost config refresh-certs` to activate them for new TLS connections without restarting `dirsrv`. If the CA changed, some existing LDAPS clients might terminate their connections with `SERVER_DOWN`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Directory Server dynamic groups
Version boundary: Added in 10.2

Set `nsslapd-dynamic-lists-enabled: on` under `cn=config,cn=ldbm database,cn=plugins,cn=config`. By default entries with object class `groupOfURLs` use the LDAP search URLs in `memberUrl` to populate `member` with matching DNs. Override these defaults with `nsslapd-dynamic-lists-oc`, `nsslapd-dynamic-lists-url-attr`, and `nsslapd-dynamic-lists-attr`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Directory Server MemberOf group scope
Version boundary: Added in 10.2

In `cn=MemberOf Plugin,cn=plugins,cn=config`, use the multivalued `memberOfSpecificGroupFilter` and `memberOfExcludeSpecificGroupFilter` attributes to include or exclude groups by LDAP filter. Use `memberOfSpecificGroupOC` to select groups by object class.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Directory Server uniqueness matching and subtree exclusions
Version boundary: Added in 10.1

Use `--exclude-subtree` with `dsconf plugin attr-uniq set` or set **Excluded Subtrees** in the web console to skip Attribute Uniqueness checks under a specified DN. The plugin also accepts a custom matching rule, as in this setting for case-insensitive comparison of `cn` values.

```ldif
uniqueness-attribute-name: cn:caseIgnoreMatch:
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>
