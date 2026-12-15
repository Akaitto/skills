# Akaitto CLI Reference

Command reference for the Akaitto CLI (`@akaitto/cli`). Global flags: `--json`, `--base-url <url>`, `--yes`, `--help` (after a command group, such as `akaitto workflows --help`, it lists only that group). `akaitto --version` prints the installed version.

## Invocation

```bash
export AKAITTO_API_URL=https://api.akaitto.com   # the default; local development: http://localhost:8180 (no /v1)
export AKAITTO_API_KEY=<api-key>
akaitto <command> --json
```

`AKAITTO_CONFIG` selects the config file (default `~/.akaitto/config.json`). An environment
`AKAITTO_API_KEY` overrides the saved OAuth profile and is never persisted.

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | General error (connection OAuth failure, reauth required, a command the credential type cannot run, or no credential at all: organization-scoped commands then fail with "This operation has no organization transport for this credential." before any request) |
| `2` | Validation failed |
| `3` | Server `401`: credential invalid, expired or revoked |
| `4` | Resource not found |
| `5` | Confirmed contract gap (today: the browser-to-CLI OAuth login is unavailable on this API); do not retry, use `AKAITTO_API_KEY` |

## Discover

| Command | Notes |
| --- | --- |
| `discover` | Local product metadata |
| `discover workflows` | Node registry; without a credential or a reachable server, the copy built into the CLI |
| `discover node <type>` | Required fields for a node type |
| `discover connections` | Provider catalog |
| `discover compatibility` | Contract versions the API serves |
| `discover models --capability <cap>` | Requires capability (`chat`, `kb_embedding` for knowledge bases, `embeddings`, …) |

## Account

| Command | Notes |
| --- | --- |
| `login` | Browser sign-in with `--provider <google\|github>` (default `google`) and a loopback callback on `127.0.0.1`; `--port` (default 17891) |
| `logout` | Clears the saved OAuth profile; does nothing while `AKAITTO_API_KEY` is set |
| `whoami` | User session only; rejects API keys. Shows the organization and role, not the email or name |
| `account usage` | |
| `account orgs` | |
| `api-keys list` | Read-only; keys are created and revoked in the web app |
| `api-keys scopes` | Available scopes |

OAuth requests use the organization stored in the active profile; API keys use their bound
organization. For API keys, verify access with `discover models --capability chat --json`
using `models:read`; exit code `0` is success even if the list is empty. Confirm the key's
organization in the API Keys page before writes; this query does not identify the tenant.
For OAuth, unset `AKAITTO_API_KEY` and confirm the intended tenant with `whoami`. There is no
organization-switch command.

## Connections

| Command | Notes |
| --- | --- |
| `connections list` | Provider and status; the connected account's email is not shown |
| `connections catalog` | |
| `connections capabilities` | Global catalog |
| `connections capabilities <provider>` | Provider triggers/actions |
| `connections capabilities enabled` | |
| `connections login <provider>` | Polls until terminal state |
| `connections auth-session <session_id>` | Debug helper |
| `connections test <provider>` | |
| `connections disconnect <provider>` | Requires `--yes` |

### Gmail capability keys

| Key | Kind | Use |
| --- | --- | --- |
| `gmail.trigger.new_email` | trigger (polling) | `connection_trigger.binding_key` |
| `gmail.action.send_email` | action | `connection_action.binding_key` |
| `gmail.action.list_emails` | action | Manual/list flows |
| `gmail.action.get_email` | action | Fetch by id |

## Knowledge

| Command | Notes |
| --- | --- |
| `knowledge list` | |
| `knowledge get <kb-id>` | |
| `knowledge create` | `--name` required; optional `--embedding-model`, `--embedding-provider`, `--rag-generation-model`, `--reranker-model`, `--chunk-size`, `--chunk-overlap`, `--description`, `--language`, `--vector-index-profile` |
| `knowledge update <kb-id>` | Sends only explicit typed fields; accepts the create fields; requires at least one update field |
| `knowledge documents list <kb-id>` | |
| `knowledge documents upload <kb-id> <file>` | `--wait-ready`, `--timeout-ms` |
| `knowledge documents delete <kb-id> <doc-id>` | Requires `--yes` |
| `knowledge documents reprocess <kb-id> <doc-id>` | |
| `knowledge reprocess <kb-id>` | Requires `--yes` |
| `knowledge readiness <kb-id>` | |

Use `knowledge update <kb-id> --reranker-model <model-id> --json` to change an existing KB's
reranker. Discover a compatible model first; `akaitto knowledge update --help` lists the
supported fields.

### KB models vs workflow nodes

Embedding, reranker, and answer-generation models are configured on the **knowledge base** through
`knowledge create` or `knowledge update`, not on the `rag_query` workflow node. Table-parser model
settings have been removed from KB ingestion; do not invent a `--table-parser-model` flag or a KB
API field. The `rag_query` node only references `knowledge_base_id`, `mode` (`answer` | `retrieve`),
and retrieval parameters (`query`, `top_k`, `min_score`, `generate_answer`).

## Agents

| Command | Notes |
| --- | --- |
| `agents list` | |
| `agents get <id>` | |
| `agents create` | `--name`; optional `--model`, `--premise-file` |
| `agents delete <id>` | Requires `--yes` |
| `agents templates` | Agent templates |
| `agents tools` | Tools that can be attached |
| `agents update <id>` | |
| `agents attach-kb <agent-id> <kb-id>` | |
| `agents detach-kb <agent-id> <kb-id>` | |
| `agents attach-tool <agent-id>` | `--tool <name>` or `--tool-id <id>` (mutually exclusive); optional `--config-override <json>` |
| `agents detach-tool <agent-id> <tool-id>` | `tool_id` is the Tool's public id, not the binding id |

## Workflows

| Command | Notes |
| --- | --- |
| `workflows registry` | Same as `discover workflows` |
| `workflows node <type>` | |
| `workflows list` | |
| `workflows get <id>` | |
| `workflows export <id>` | Optional `--out file.json` |
| `workflows validate <file>` | Local check against the registry; prints `issues` (exit `2`) and `warnings` |
| `workflows import <file>` | Creates draft in the authenticated active organization |
| `workflows create <name>` | Creates draft in the authenticated active organization |
| `workflows publish <id>` | Publishes the workflow as an API deployment; `--version-id` (default: newest; must be the workflow's published version: run `workflows activate` first (and again after any `workflows update --config-file`), otherwise the command fails with exit `2`), `--name`, `--rate-limit`, `--auth-mode`, `--routes-file` |
| `workflows templates` | Builtin templates |
| `workflows from-template <key>` | Creates draft in the authenticated active organization |
| `workflows update <id>` | `--name`, `--description`, `--status`, `--config-file` |
| `workflows activate <id>` | Sets `status: active` |
| `workflows run <id>` | `--input`, `--entry-node`, `--wait`. Shows status and error code, not the output |
| `workflows executions <id>` | |
| `workflows executions get <id> <execution-id>` | `workflows execution` remains an alias |
| `workflows executions cancel <id> <execution-id>` | Requires `--yes` |
| `workflows executions node-results <id> <execution-id>` | `node-result <id> <execution-id> <node-id>` reads one node |

## Deployments

| Command | Notes |
| --- | --- |
| `deployments list` | |
| `deployments get <deployment-id>` | |
| `deployments create <name>` | `--rate-limit`, `--routes-file` (sent unchanged: a plain array of routes, each with `workflow_id` and the published `workflow_version_id`); prefer `workflows publish` |
| `deployments update <deployment-id>` | `--name`, `--active`/`--inactive`, `--auth-mode <client_credentials\|signed_url\|none>`, `--rate-limit` |
| `deployments delete <deployment-id>` | Requires `--yes` |
| `deployments openapi <deployment-id>` | Public URL in `servers[0].url`, one `paths` entry per route |
| `deployments executions <deployment-id>` | `--limit`, `--cursor` |
| `deployments executions get <deployment-id> <execution-id>` | |
| `deployments routes create <deployment-id>` | `--workflow-id`, `--workflow-version-id` (the published version), `--entry-node`, `--response-node`, `--path`, `--method`, `--description` |
| `deployments routes update <deployment-id> <route-id>` | `--path`, `--method`, `--description`, `--workflow-id`, `--workflow-version-id` (a new one must be the published version), `--entry-node`, `--response-node` |
| `deployments routes delete <deployment-id> <route-id>` | Requires `--yes` |
| `deployments clients create <deployment-id>` | `--name`, `--platform-hint <backend\|cli\|ci\|claude_code\|harness\|other>` |
| `deployments clients list <deployment-id>` | |
| `deployments clients get <deployment-id> <client-id>` | |
| `deployments clients update <deployment-id> <client-id>` | `--name`, `--platform-hint`, `--status <active\|inactive>`, `--rate-limit` |
| `deployments clients routes <deployment-id> <client-id>` | `--access-mode <all\|selected>`, `--route-ids <id,id>` |
| `deployments clients archive <deployment-id> <client-id>` | Requires `--yes` |
| `deployments credentials list <deployment-id> <client-id>` | Metadata only; secrets are issued in the web app |

Routes file for `workflows publish --routes-file` (array or `{ "routes": [...] }`):

```json
{ "routes": [{ "path": "/support", "method": "POST", "entry_node_id": "question_in", "response_node_id": "api_response", "description": "..." }] }
```

`workflow_id` and `workflow_version_id` default to the published workflow and its newest version (or `--version-id`). The version must be the workflow's published version: run `workflows activate` first (and again after any `workflows update --config-file`), otherwise the command fails with exit `2`. The same applies to `deployments routes create|update --workflow-version-id`. The `{ "routes": [...] }` shape and these defaults apply only to `workflows publish`; `deployments create --routes-file` sends the file unchanged.

## Platform (read-only)

| Command | Notes |
| --- | --- |
| `platform health` | Liveness only |
| `platform ready` | Dependency readiness |
| `ai-runtime models defaults\|taxonomy` | Read-only model metadata |

## Workflow import JSON (v2.0 flat shape)

```json
{
  "version": "2.0",
  "name": "My Workflow",
  "description": null,
  "nodes": [{ "id": "...", "type": "...", "data": {} }],
  "edges": [{ "id": "...", "source": "...", "target": "...", "sourceHandle": "...", "targetHandle": "..." }],
  "variables": [],
  "entry_points": []
}
```

Legacy `config` wrappers are normalized on import; do not emit conflicting top-level and nested graphs.

## Template reference syntax

Node outputs are referenced as `{{node_id.field}}` (dot paths supported):

| Node type | Common output fields |
| --- | --- |
| `connection_trigger` | `provider`, `capability.binding_key`, `capability.capability_key`, `payload.*` (Gmail: `payload.id`, `payload.thread_id`, `payload.label_ids`, `payload.headers.Subject`, `payload.headers.From`, `payload.headers.To`, `payload.headers.Date`; no body, fetch it with `gmail.action.get_email`), `metadata.event_id` |
| `rag_query` | `answer`, `chunks`, `sources`, `used_context`, `readiness`, `mode` |
| `llm_chat` | `response`, `model`, `tokens_used`, `tokens_in`, `tokens_out` |
| `if_condition` | `result`, `output_handle_id` |
| `connection_action` | `provider`, `capability.binding_key`, `capability.capability_key`, `result`, `metadata.status` |
| `input_text` | `text` |
| `agent` | `response`, `agent_id`, `agent_name`, `model`, `tokens_used` |
| `response` | `status_code`, `content_type`, `body` |
| `output_text` | `text` (via `text_template` in node config) |

Examples:

- `{{gmail_in.payload.headers.From}}`
- `{{triage_llm.response}}`
- `{{kb_rag.mode}}`

## Connection OAuth polling

`connections login <provider>`:

1. Starts an authorization session for the provider
2. Open `authorize_url` in browser; when no browser can be opened, the URL is printed to stderr
3. Polls the session every 2s, max 5 minutes
4. `completed` → exit `0`; terminal failure → exit `1`

## What is not shown

Fields that hold what a run processed or who a person is are printed as
`[not shown by the CLI: open it in the Akaitto app]`: execution `output` and `error_message`,
node `preview_payload` and `result_envelope` content, deployment `input_data` and `output_data`,
and the emails and names in `whoami` and `connections list`. No flag changes this. The CLI has
no command to search a knowledge base, chat with an agent, call a deployed endpoint or read
traces, analytics, evaluations or training.

## Validation and supported behavior

`workflows validate` validates locally; it does not ask the backend or certify
runtime readiness.  Exit **5** reports a confirmed
backend contract gap, not an expected result of every local validation or login.

The `@akaitto/cli` package README covers authentication, authorization and exit codes;
`akaitto --help` lists the supported commands.
