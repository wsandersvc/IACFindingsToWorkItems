# IACFindingsToWorkItems

Saves new Veracode IaC findings as Azure DevOps Work Items: one Work Item per finding.

The template reads the JSON output of a Veracode CLI IaC scan and creates Work Items for three types of finding:

- **Misconfigurations** (`configs` in the scan file), for example a Terraform resource or Dockerfile that breaks a rule.
- **Secrets** (`secrets`), for example a hard-coded access key.
- **Vulnerabilities** (`vulnerabilities.matches`), for example a vulnerable package found in the scanned source or image.

## Requirements:
- A Veracode CLI IaC scan whose results are written as JSON (for example `iac.json`). The file is an object with a `configs` array, a `secrets` array and a `vulnerabilities` object with a `matches` array. A missing, `null` or empty section simply creates no tickets.
- The scan file is read from disk, so the scan has to run in the same job as this template (or the file has to be downloaded into the job before the template runs).
- Azure DevOps API credentials able to read and write Work Items.
- Add the credential's token as a secret variable called AZURE_API_CREDENTIALS. If it is not set, the steps stop with an error and create nothing.
- The agent needs `bash`, `jq` (version 1.6 or later), `curl` and `openssl` on its PATH, plus the usual `sed`, `awk`, `tr` and `cut`. `openssl` is used for the short hash in misconfiguration titles: without it `CreateConfigTickets` logs an error and ends with exit code 1 before it creates anything (the secret and vulnerability steps do not need it).
- Tested on Linux and macOS (bash 3.2 and 4+). Windows agents (Git Bash with a native `jq`) are untested. The steps strip the carriage returns that a Windows `jq` adds to its output, but that has only been checked with a stand-in `jq`, not on a real Windows agent.
- The template can be included only once per job: its step names (`WriteHelpers`, `CreateConfigTickets`, `CreateSecretTickets`, `CreateVulnerabilityTickets`) are fixed, and the steps share one helper file in the agent's temp directory.

## Parameters:
### Mandatory:
These four parameters have no default, so Azure DevOps refuses to queue a pipeline that leaves one out, and it also refuses a parameter name the template does not declare (for example `project:` instead of `project_name:`). The `WriteHelpers` step also stops with an error, before any request is sent, if `organization`, `project_name` or `issue_type` is empty or blank, and each finding step stops the same way if `json_file` is.
- json_file: path of the JSON output file of the IaC scan (relative paths are relative to the step's working directory, by default the repository checkout)
- issue_type: the type of Work Item to be created
- organization: the name of your Azure DevOps organization (used to create the URL to call the api; special characters such as spaces are percent-encoded)
- project_name: the name of your Azure DevOps project (used to create the URL to call the api; special characters such as spaces are percent-encoded, so `My Project` works) and the project the duplicate check is limited to

### Optional:
All optional parameters are text. The `*_Name` parameters only replace the label displayed inside the created tickets (and the type word in the title for the `Title_*_Name` ones); the defaults are shown in quotes.

General:
- Ticket_Title_Prefix: a prefix added to the title of all Work Items created - defaults to 'Veracode IAC - '. Trailing spaces are removed and exactly one space is put after the prefix (nothing for an empty or blank prefix), so `Veracode IAC -` and `Veracode IAC - ` give the same titles even when the pipeline trims the trailing space
- Azure_Base_Directory: defines the Azure DevOps server URL (include the full url up to the path). Used to set up the template on a self-hosted instance - defaults to 'https://dev.azure.com'
- Excluded_States: comma-separated list of Work Item states that do not count when looking for an existing ticket with the same title. A ticket in one of these states does not stop a new one being created - defaults to 'Closed,Removed,Done' (covers the Basic, Agile, Scrum and CMMI processes)
- Title_Misconfiguration_Name: the word used for misconfigurations in the title - defaults to 'Misconfiguration'
- Title_Secret_Name: the word used for secrets in the title - defaults to 'Secret'
- Title_Vulnerability_Name: the word used for vulnerabilities in the title - defaults to 'Vulnerability'

Labels used by more than one type of ticket:
- Severity_Name - defaults to 'Severity'
- Overview_Name - defaults to 'Overview' (misconfigurations and vulnerabilities)
- Rule_ID_Name - defaults to 'Rule ID' (misconfigurations and secrets)
- File_Name - defaults to 'File' (misconfigurations and secrets)
- Lines_Name - defaults to 'Lines' (misconfigurations and secrets)
- Code_Name - defaults to 'Affected Code' (misconfigurations and secrets)
- References_Name - defaults to 'References' (misconfigurations and vulnerabilities)

Misconfiguration labels:
- Finding_Name - defaults to 'Finding'
- Check_Type_Name - defaults to 'Check Type'
- Provider_Name - defaults to 'Provider'
- Service_Name - defaults to 'Service'
- Resource_Name - defaults to 'Resource'
- Resolution_Name - defaults to 'Resolution'

Secret labels and text:
- Secret_Type_Name - defaults to 'Secret Type'
- Category_Name - defaults to 'Category'
- Match_Name - defaults to 'Match'
- Recommended_Action_Name - defaults to 'Recommended Action'
- Recommended_Action_Text: the paragraph shown under the Recommended Action heading of every secret ticket (set it to an empty string to leave the section out) - defaults to 'Treat this credential as compromised: revoke or rotate it, remove it from source control, and load it from a secret store instead. Removing the line alone does not remove it from git history.'

Vulnerability labels:
- Vulnerability_ID_Name - defaults to 'Vulnerability ID'
- CVE_Name - defaults to 'CVE'
- CVSS_Score_Name - defaults to 'CVSS Score'
- CVSS_Vector_Name - defaults to 'CVSS Vector'
- CWE_Name - defaults to 'CWE'
- EPSS_Name - defaults to 'EPSS'
- Package_Name - defaults to 'Package'
- Installed_Version_Name - defaults to 'Installed Version'
- Ecosystem_Name - defaults to 'Ecosystem'
- Location_Name - defaults to 'Location'
- Affected_Versions_Name - defaults to 'Affected Versions'
- Fix_Status_Name - defaults to 'Fix Status'
- Fixed_Versions_Name - defaults to 'Fixed Versions'

## Titles and tags:
Titles are limited to 255 characters. When one is longer, the leading parts are kept and the text is cut (for misconfigurations the cut happens before the `[<hash>]` suffix, which is always kept), so the same finding always gets the same title. `<prefix>` is Ticket_Title_Prefix.

| Finding | Title |
| --- | --- |
| Misconfiguration | `<prefix>Misconfiguration - <ID> - <Target> - <Resource> [<hash>]` |
| Secret | `<prefix>Secret - <Title> - <Target>:<StartLine>` |
| Vulnerability | `<prefix>Vulnerability - <vulnerability id> - <package>@<version> - <first location path without a leading "/">` |

- `<hash>` is the first 6 hexadecimal characters of the SHA-1 of `<Message>|<StartLine>` (the line is empty when the scan has none). It tells apart findings of the same rule in the same file and resource.
- Parts that the scan does not provide are left out together with their separator: no resource (for example the Dockerfile findings) leaves out ` - <Resource>`, no target leaves out ` - <Target>`, no start line leaves out `:<StartLine>`, and so on.
- When a secret title is cut to 255 characters, the path is cut but `:<StartLine>` is kept, so two secrets in one very long path still get different titles. A cut title never ends in a space.
- Tags are `Veracode-IAC; <misconfiguration|secret|vulnerability>; severity:<severity in lowercase>`, for example `Veracode-IAC; secret; severity:critical`.

Each ticket description has the severity, the identifying fields, and where the scan has them the code lines (the flagged lines highlighted), the rule overview, the resolution and the references (the first 5 for vulnerabilities).

## Behavior:
- The template only creates Work Items. It never updates, comments on or closes an existing ticket.
- Before creating a ticket it asks Azure DevOps whether a Work Item of type `issue_type` with exactly the same title exists in the project (the query is limited to `project_name` with `[System.TeamProject] = @project`), ignoring the states in `Excluded_States`. If it does, nothing is created and the finding is counted as a duplicate. The check is by title within the whole Azure DevOps project, so two repositories in one project that have findings with the same path, resource and rule can suppress each other's tickets.
- Because Closed, Removed and Done tickets are ignored by that check, a finding that was closed (for example as "won't fix") is created again on the next run for as long as the scan still reports it. Change `Excluded_States` if you want a different behavior.
- The config hash and the secret title contain line numbers. Editing a file so that lines shift gives that file's misconfigurations and secrets new titles, so new tickets are created for them (the old ones stay as they are). Vulnerability titles have no line numbers.
- There are four steps: `WriteHelpers`, then `CreateConfigTickets`, `CreateSecretTickets` and `CreateVulnerabilityTickets`. They run with `continueOnError: true`, so a failing step does not stop the pipeline.
- A ticket that cannot be created is logged as a warning, counted as failed and the step goes on with the next finding. A finding without its identifying fields (ID, Title or vulnerability id) is skipped the same way. If any finding failed, the step ends with exit code 1 and the pipeline run shows "succeeded with issues".
- If the check for an existing ticket fails (an HTTP error, or a response that is not a Work Item list), nothing is created for that finding, so a ticket that may be a duplicate is never created. It is logged as a warning and counted as failed.
- HTTP 429 (throttling) is retried up to 3 times, waiting for the `Retry-After` time (at most 60 seconds, 2 seconds if there is none).
- Every `curl` call gives up after 30 seconds without a connection and after 120 seconds in total, so a hung request fails that finding (counted as failed) instead of blocking the step.
- A misconfiguration with a very large `Code.Lines` (the code excerpt) can make the description larger than Azure DevOps accepts. The create call then fails with an HTTP error, which is logged as a warning and counted as failed; the step goes on with the next finding. Nothing truncates the description.
- A scan file that cannot be read as a JSON object fails the step with a warning; nothing is created.
- A failed create or failed check also prints the request it made (`POST <url>`), its `Content-Type`, and the first 300 characters of the reply on the same warning line (the token is never printed), so an HTTP error such as a 404 from a wrong URL can be diagnosed from the log.
- Each step prints the totals: `Created: <n>, duplicates: <n>, failed: <n>`.

## Security notes:
- `organization`, `project_name`, `issue_type`, `Azure_Base_Directory` and `Excluded_States` are handed to the steps through environment variables and written to the helper file shell-quoted, so their values are never run as code. They are also quoted in the queries sent to Azure DevOps (a single quote in a title or state is doubled).
- `json_file` and `Ticket_Title_Prefix` are passed to the three finding steps the same way, through their `env:` mapping (`IAC_JSON_FILE` and `IAC_TITLE_PREFIX`), so they are never part of the script text either. Quotes, `$`, backticks, line breaks and a line made only of `IAC_PARAMETERS_EOF` in these two values are harmless, which matters because they are the parameters most likely to be set when a run is queued.
- The remaining parameters (`Recommended_Action_Text` and all the `*_Name` labels) are text written by whoever authors the pipeline. They are placed one value per line in a quoted here-document in each step, so characters like quotes, `$` and backticks are harmless. What it does not protect against: each value has to be a single line. A line break in a value shifts the values that follow it onto the wrong labels, and a value that contains a line made only of `IAC_PARAMETERS_EOF` ends the here-document early, so the text after it would run as shell commands in the job. Do not feed these label parameters with untrusted input (for example free-text runtime parameters filled in by whoever queues the run). Azure's own `$(name)` macro syntax in a value is expanded by Azure before the step runs.
- In the ticket, labels, the recommended action text and every value from the scan are HTML-escaped, and links are only made for http(s) URLs. The one exception is the rule description of a misconfiguration (the Overview), which is HTML from the scanner's rule data and is inserted as it is.
- The API token is passed to `curl` on the command line (`curl -u`). Azure DevOps masks secret variables in the pipeline log, but the token is visible in the process list of the agent while `curl` runs, so use a dedicated agent or a token with the minimum scope.
- The scanner already masks secret values (for example `export AWS_ACCESS_KEY_ID=********************`). The template only escapes and shows that masked text and never tries to recover the real value. The ANSI-coloured `Highlighted` field of the scan is not used.

## Usage:
- Add the yml file to your project
- Run the Veracode CLI IaC scan in the job and write its results as a JSON file at the path you pass as `json_file`. The file must have the top-level keys `configs`, `secrets` and `vulnerabilities.matches` (see Requirements). The exact CLI invocation and flags depend on the Veracode CLI version; see the Veracode CLI documentation for producing JSON output from an IaC (directory) scan.
- Call the template yml file after the scan step, as below:
```
- template: IACFindingsToWorkItems.yml
  parameters:
    json_file: 'iac.json'
    issue_type: 'Issue'
    organization: 'ORGANIZATION NAME'
    project_name: 'PROJECT NAME'   # not "project"
```
- Make sure the secret variable AZURE_API_CREDENTIALS is defined for the pipeline.

## Testing:
The tests run the template's steps against a fake `curl`, so nothing is sent to Azure DevOps.

```
bash tests/run.sh
```

- Requires `bash` (3.2 or later), `jq`, `curl`, `openssl` and `python3` with PyYAML (`pip install pyyaml`). `shellcheck` is optional: when it is installed, every step and the generated helper file are checked with `shellcheck -s bash -S warning`.
- `test_full_terragoat_scan` runs all three steps over the complete sample scan (`../terragoat/iac.json`, or the file in `IAC_SAMPLE_JSON`) and takes a couple of minutes. It is skipped when the file is missing; set `IAC_SKIP_SAMPLE=1` to skip it for a quick run. A test that skips itself is shown as `SKIP <name>` with the reason (it is not a pass), and the summary counts skipped tests separately.
