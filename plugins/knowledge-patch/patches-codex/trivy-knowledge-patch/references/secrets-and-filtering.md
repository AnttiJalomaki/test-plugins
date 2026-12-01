# Secrets and Filtering

## Configure secret scanning and exclusions

### Secret scanner exclusions

(0.71.0) Secret scanner configuration can customize which directories, files, and file extensions the scanner skips.

### Secret scanner configuration files

(0.71.0) Secret scans skip the configuration file used to configure the secret scanner.

### Python package metadata in secret scans

(0.62.0) Secret scans skip Python package metadata directories ending in `.dist-info`.

### Client/server secret inspection

(0.60.0) Secret scans in client/server mode inspect the data handled by the configuration analyzer.

## Interpret secret findings

### Secret match length

(0.63.0) Secret detection filters matches by length, so short example values may stop producing findings.

### UTF-8 in secret scans

(0.65.0) Secret scanning validates UTF-8 to prevent invalid text from causing protobuf marshalling failures.

### Multiline secret locations

(0.65.0) Secret findings report corrected line numbers for matches that span multiple lines.

## Recognize credential formats

### Symfony default secret key

(0.69.0) Secret scanning detects Symfony's default secret key.

### Azure secret detection

(0.71.0) Secret scans include additional rules for Azure credentials.

### Maven secret detection

(0.71.0) Secret scans can detect passwords and passphrases in Maven's `settings.xml` and `settings-security.xml`.

### OpenAI secret detection

(0.72.0) Secret scans can detect OpenAI credentials.

### GitHub App installation tokens

(0.72.0) Secret scans recognize the stateless format for GitHub App installation tokens.

## Filter findings with Rego

### Rego finding filters

(0.68.0) Rego ignore policies can filter findings by type.
