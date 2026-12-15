# Gmail KB Triage Runbook

End-to-end checklist for the example workflow in `gmail-kb-triage-workflow.json`. Commands are subcommands of `akaitto`, run from this skill's directory. Always pass `--json` for agent automation.

## Prerequisites

- Akaitto reachable: `platform health --json`.
- `AKAITTO_API_URL` set to the instance (`http://localhost:8180` in local development).
- `AKAITTO_API_KEY=<api-key>` for automation, or interactive `akaitto login`, which the user approves in the Akaitto app; see the `@akaitto/cli` package README.

## Checklist

1. **Verify auth** — for API keys, use `discover models --capability chat --json` with `models:read`; exit code `0` is success even for an empty list. For OAuth, unset `AKAITTO_API_KEY` and use `whoami --json`. API keys cannot use `whoami`.
2. **Confirm org context** — for API keys, check the organization in the API Keys page where the key was issued; the model query does not identify it. For OAuth, `whoami` must identify the intended tenant. API keys use their bound organization and OAuth uses the active profile; the CLI has no organization-switch command.
3. **Discover product surface** — `discover --json`.
4. **Load workflow registry** — `workflows registry --json` (or `discover workflows --json`).
5. **Pick chat model** — `discover models --capability chat --json`. The example hard-codes `Qwen/Qwen2.5-7B-Instruct`; replace it in your copy (step 13) with an id from this list.
6. **List connections** — `connections list --json`.
7. **Human approval → OAuth Gmail** — a person with an owner or admin login session runs `connections login <provider>` (use `gmail`); an API key gets `403` (browser opens, or the authorization URL is printed when none can; polls up to 5 min).
8. **Capability from an admin** — an organization admin enables `gmail.trigger.new_email` in the web app; the CLI cannot enable it. The example sends nothing, so it does not need `gmail.action.send_email`.
9. **Verify enabled capabilities** — `connections capabilities enabled --json`; stop if the trigger is missing.
10. **Create knowledge base** — `knowledge create --name "Support Playbook" --embedding-model <embedding-model-id> --json`, with an id from `discover models --capability kb_embedding --json` (adjust model flags as needed).
11. **Upload playbook doc** — `knowledge documents upload <kb-id> ./playbook.pdf --wait-ready --json`.
12. **Confirm KB readiness** — `knowledge readiness <kb-id> --json` (status should be `ready`).
13. **Bind KB and model** — copy the example outside the skill and replace `__KB_ID__` in the copy with the KB id from step 10 and `Qwen/Qwen2.5-7B-Instruct` with the chat model id from step 5, so the example keeps its placeholder: `cp examples/gmail-kb-triage-workflow.json "${TMPDIR:-/tmp}/gmail-kb-triage.json"`.
14. **Validate workflow JSON** — `workflows validate "${TMPDIR:-/tmp}/gmail-kb-triage.json" --json` (exit **2** = fix contract issues).
15. **Human approval → import** — `workflows import "${TMPDIR:-/tmp}/gmail-kb-triage.json" --json` (creates **draft** in the active organization confirmed in step 2).
16. **Human approval → activate** — `workflows activate <workflow-id> --json`. From now on the trigger runs the workflow on every new email in the background.
17. **Human approval → manual run & inspect** — `workflows run <workflow-id> --input examples/simulated-gmail-input.json --entry-node gmail_in --wait --json` (the import keeps the file's node ids; exit **1** when the run finishes `failed` or `cancelled`), then `workflows executions <workflow-id> --json` and `workflows executions get <workflow-id> <execution-id> --json`. These show the status, the node that failed and its error code; the email and the text the workflow produced are read in the Akaitto app, not here.

## Notes

- **Invented data only:** test with `simulated-gmail-input.json` or another made-up message. Never copy a real email into an input file.
- **Manual run only for triggers:** Production Gmail polling runs in the background; CLI testing uses `simulated-gmail-input.json` with `--entry-node gmail_in`. Its `data` object becomes `gmail_in.payload`, in the same shape the poller delivers: `id`, `thread_id`, `label_ids` and `headers` (`Subject`, `From`, `To`, `Date`).
- **No email body:** the trigger does not deliver the body, so the example classifies on subject and sender only. To read the body, add a `gmail.action.get_email` step (needs that capability enabled).
- **Reauth:** If the Gmail connection needs re-authorization, rerun `connections login <provider>` (use `gmail`).
- **No silent side effects:** Do not import, activate, or run without explicit user approval.
- **Nothing is sent:** urgent emails end in `display_urgent` with the playbook guidance for a human to write the reply. The LLM answers with one word (`URGENT` or `ROUTINE`) and nothing else, so the `contains "URGENT"` rule cannot match text from a summary or a drafted reply. Do not add a `gmail.action.send_email` step that replies to the sender with LLM output: the sender controls the email the LLM reads.
- **Destructive ops:** Require `--yes` plus approval (`connections disconnect`, document delete, etc.).

## Dry run (offline)

```bash
akaitto workflows validate examples/gmail-kb-triage-workflow.json --json
```
