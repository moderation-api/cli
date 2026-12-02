## modapi campaigns create

Create a campaign

### Synopsis

Create a campaign with its registration. Create each campaign before it sends its first message, so its messages are checked against the registration from the first message. A moderation request with an unknown campaign ID creates a campaign with no registration. Use the update endpoint to add the registration to such a campaign.

```
modapi campaigns create [flags]
```

### Examples

```
  modapi campaigns create --id CX7Y2KP
```

### Options

```
  -a, --account-id string                    The ID of the account in your system that sends for this campaign.
      --body string                          Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
  -b, --brand-id string                      string value
      --declared string                      What the registration declared about the content. Use 'null' for a value that you do not know.
      --description string                   What the campaign is for, as registered (for example the TCR campaign description). Each new group of similar messages is compared with it.
  -h, --help                                 help for create
  -i, --id string                            Your ID for the campaign, for example the TCR campaign ID. [required]
  -n, --name string                          The name of the campaign.
  -p, --project-id string                    The project to act on, by ID or name. Required with an organization key unless the key reaches only one project; list projects with GET /projects. A project key acts on its own project and needs no value: naming another one is an error.
  -r, --registered-brand-names stringArray   The brand names in the registration. Messages are expected to use one of them as the sender name. Maximum 20.
      --sample-messages stringArray          The sample messages in the registration. Maximum 20. They are the baseline that later messages are compared with.
      --schema                               Print the exact JSON Schema of the request body and exit
      --sub-account-id string                The ID of the sub-account in your system that sends for this campaign.
  -u, --use-cases stringArray                The registered use cases, as TCR codes, for example '["CUSTOMER_CARE"]'. For a MIXED or LOW_VOLUME campaign, send its sub-use cases, for example '["ACCOUNT_NOTIFICATION", "CUSTOMER_CARE", "MARKETING"]'. Each new group of similar messages is compared with them. Known codes: 2FA, ACCOUNT_NOTIFICATION, CUSTOMER_CARE, DELIVERY_NOTIFICATION, FRAUD_ALERT, HIGHER_EDUCATION, MARKETING, POLLING_VOTING, PUBLIC_SERVICE_ANNOUNCEMENT, SECURITY_ALERT, MIXED, LOW_VOLUME, AGENTS_FRANCHISES, CHARITY, EMERGENCY, K12_EDUCATION, POLITICAL, PROXY, PUBLIC_SAFETY_RESTRICTED, SOCIAL, SWEEPSTAKE. A code that is not in this list is also accepted. Maximum 10.
  -w, --websites stringArray                 The websites in the registration. Links in messages are expected to go to one of them. Maximum 20.
```

### Options inherited from parent commands

```
      --agent-mode             Enable structured errors and default TOON output for AI coding agents. Automatically enabled when a known agent environment is detected (CLAUDECODE, CURSOR_AGENT, etc.). Use --agent-mode=false to disable.
      --color string           Control colored output: auto (color when output is a TTY), always, or never. Respects NO_COLOR and FORCE_COLOR env vars. (default "auto")
  -d, --debug                  Log request and response diagnostics to stderr
      --dry-run                Preview API requests without sending them (no network, no OS keychain). Human preview on stderr; with -o json or --jq, one JSON object per request on stdout. Local mutation commands (auth login, auth logout and configure) make no request: they skip prompts and writes and report a no-op (stderr, or one JSON object on stdout in the machine form)
  -H, --header stringArray     Set a custom HTTP request header (format: "Key: Value"). Can be specified multiple times.
      --include-headers        Include HTTP response headers in the output
      --interactive            Prompt for missing inputs and open guided configure/auth forms (forms fall back to line prompts on stdin off-TTY) (default true)
  -q, --jq string              Filter and transform output using a jq expression (e.g., '.name', '.items[] | .id')
      --no-interactive         Disable all interactive features (auto-prompting, explorer auto-launch, TUI forms)
      --no-keyring             Never read or write the OS keychain; store secrets in the config file instead (env: MODAPI_NO_KEYRING)
  -o, --output-format string   Specify the output format. Options: pretty, json, yaml, table, toon. (default "pretty")
      --raw-output             Write --jq string results as raw text instead of JSON strings (like jq -r); non-string results stay JSON
      --secret-key string      HTTP Bearer
      --server string          Select a server by index (for indexed servers) or name (for named servers)
      --server-url string      Override the default server URL
      --timeout string         HTTP request timeout (e.g., 30s, 5m, 100ms)
      --usage                  Print the CLI Usage schema in KDL format
```

### SEE ALSO

* [modapi campaigns](modapi_campaigns.md)	 - Operations for campaigns

### Machine interface

* `modapi campaigns create --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `modapi campaigns create --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `modapi campaigns create --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
