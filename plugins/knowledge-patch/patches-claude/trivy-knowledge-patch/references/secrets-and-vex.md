# Secrets and VEX

## Secret scan scope and exclusions

### Secret scanner exclusions (0.71.0)

Secret scanner configuration can customize which directories, files, and file extensions the scanner skips.

### Secret scanner configuration files (0.71.0)

Secret scans skip the configuration file used to configure the secret scanner.

### Python package metadata in secret scans (0.62.0)

Secret scans skip Python package metadata directories ending in `.dist-info`.

### Client/server secret inspection (0.60.0)

Secret scans in client/server mode inspect the data handled by the configuration analyzer.

## Secret matches and locations

### Secret match length (0.63.0)

Secret detection filters matches by length, so short example values may stop producing findings.

### UTF-8 in secret scans (0.65.0)

Secret scanning validates UTF-8 to prevent invalid text from causing protobuf marshalling failures.

### Multiline secret locations (0.65.0)

Secret findings report corrected line numbers for matches that span multiple lines.

## Credential detection

### Symfony default secret key (0.69.0)

Secret scanning detects Symfony's default secret key.

### Azure secret detection (0.71.0)

Secret scans include additional rules for Azure credentials.

### Maven secret detection (0.71.0)

Secret scans can detect passwords and passphrases in Maven's `settings.xml` and `settings-security.xml`.

### OpenAI secret detection (0.72.0)

Secret scans can detect OpenAI credentials.

### GitHub App installation tokens (0.72.0)

Secret scans recognize the stateless format for GitHub App installation tokens.

## VEX discovery and repository configuration

### External VEX referenced by CycloneDX (0.60.0)

When scanning a CycloneDX SBOM, Trivy can load external VEX documents referenced by the SBOM.

### OCI-hosted VEX discovery (0.74.0)

Trivy can discover VEX documents stored as OCI artifacts. It also recognizes OpenVEX carried in generic in-toto OCI referrers.

### TLS per VEX repository (0.69.0)

Configure TLS settings separately for each VEX repository.

### VEX repository document paths (0.71.1)

Trivy loads VEX documents from within their repository directory.

### VEX repository names (0.74.0)

Trivy rejects non-local names in VEX repository configuration.

## VEX component and dependency evaluation

### OpenVEX for non-root components

Starting in 0.52.0, an OpenVEX statement can target a component below the root product in the SBOM.

### VEX handling of dependency cycles (0.67.0)

Trivy retains vulnerability findings for packages whose VEX evaluation encounters a dependency cycle.

### VEX on shared dependencies (0.68.0)

VEX evaluation tracks visits separately for each dependency path, so a package shared by multiple branches can be evaluated along each path.
