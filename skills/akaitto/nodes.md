# Workflow Node Reference

Authoring notes for the node types an agent is most likely to wire. The registry is the contract:
always confirm fields with `workflows node <type> --json` before drafting `data`, and run
`workflows validate <file> --json` after. Fields below are the ones that matter in practice, not
the full schema.

Nodes marked **side effect** change something outside the run (send, write, call out). Treat any
graph that reaches one as an approval-gated action, including runs started by a trigger in the
background.

## Inputs and triggers

| Type | Key `data` fields | Output | Notes |
| --- | --- | --- | --- |
| `input_text` | `text`, `placeholder` | `text` | Returns `text` from the run or HTTP input payload (`{"text": "..."}`), else the configured `text`. The usual entry node for a deployment route. |
| `input_image`, `input_audio`, `input_video`, `input_files` | per registry | file references | Media entry points; check the registry for the accepted payload. |
| `connection_trigger` | `kind: "trigger"`, `binding_key` | `provider`, `capability`, `payload.*`, `metadata.event_id` | **Side effect** (provider polling). Needs the connection and the enabled capability. Manual runs need `--entry-node` and a simulated payload. |
| `schedule` | `cron_expression`, `timezone` | — | Starts runs on a cron. Not allowed inside the subgraph of an HTTP deployment route. |

## Outputs

| Type | Key `data` fields | Output | Notes |
| --- | --- | --- | --- |
| `output_text` | `text_template` | `text` | "Display Text": shows a result to a human in the run. Use it to propose an action instead of performing it. |
| `output_image`, `output_audio`, `output_video`, `output_files` | per registry | — | Media results. |
| `output_space` | `kind`, `status`, `priority`, `title`, `require_success`, … | — | "Send to Inbox": posts an item to the organization's inbox. **Side effect.** |
| `response` | `text_template`, `status_code` (default `200`), `content_type` (default `application/json`) | `status_code`, `content_type`, `body` | The only node that can answer a deployment route. Templates are plain substitution with no JSON escaping: when the body embeds model output, use `content_type: "text/plain"` or the JSON can break on quotes and newlines. |

## AI

| Type | Key `data` fields | Output | Notes |
| --- | --- | --- | --- |
| `llm_chat` | `model`, `system_prompt`, `input_text`, `instructions`, `temperature`, `max_tokens`, `structured_output_mode` (`text` \| `json_object` \| `json_schema`) | `response`, `model`, `tokens_in`, `tokens_out`, `tokens_used` | Sees only what `input_text` references. Pick the model with `discover models --capability chat --json`. |
| `rag_query` | `knowledge_base_id`, `mode` (`answer` \| `retrieve`), `query`, `top_k`, `min_score`, `generate_answer` | `answer`, `chunks`, `sources`, `used_context`, `readiness`, `mode` | Models live on the knowledge base. The KB must be `ready` (`knowledge readiness <kb-id> --json`). |
| `agent` | `agent_id`, `input_text`, `capability_mode` (`model_only` \| `configured_capabilities`), `timeout` in seconds (new nodes start at 300; an empty or `0` value also means 300, and the runtime caps it at 300) | `response`, `agent_id`, `agent_name`, `model`, `tokens_*`; with capabilities also `tool_calls`, `sources` | "Worker" in the UI. `agent_id` is the agent's public UUID from `agents list --json`. `model_only` uses the agent's prompt and model, no tools or KBs. `configured_capabilities` also uses its tools and KBs, needs a user behind the run (fails with "user_id is required for workflow agent capabilities" otherwise), and skips tools that require confirmation. Built-in agents cannot be used. A turned-off Worker fails with `agent.disabled`. |
| `embeddings`, `vision`, `ocr`, `stt`, `tts`, `image_gen`, `video_gen` | per registry | per registry | Each needs a model with the matching capability (`discover models --capability <cap> --json`). Capability names: `embeddings`, `vision` and `ocr` match the node type; `stt` → `speech_to_text`, `tts` → `text_to_speech`, `image_gen` → `image_generation`, `video_gen` → `video_generation`. |
| `moderate` | per registry | `safe`, `verdict`, `categories` | Branch on `safe` with `if_condition` before using untrusted text. |
| `prompt_injection_check` | per registry | `safe`, `label`, `score` | Put it in front of any `llm_chat` or `agent` that reads outside text. |
| `pii_detect` | per registry | `text`, `entities`, `count` | Use its `text` downstream when personal data must not reach later nodes. |

## Logic and integration

| Type | Key `data` fields | Output | Notes |
| --- | --- | --- | --- |
| `if_condition` | `conditions.operator`, `conditions.rules[]` (`field`, `operator`, `value`; operators `equals`, `not_equals`, `contains`, `gt`, `lt`, `in`, `exists`, `not_exists`) | `result`, `output_handle_id` | Branch edges use `sourceHandle: "true"` / `"false"`. |
| `connection_action` | `binding_key`, `action_inputs[]` (`field_key`, `value`, `enabled`) | `provider`, `capability`, `result`, `metadata.status` | **Side effect.** Never wire it to LLM output about untrusted input. |
| `http_request` | `method` (`GET` \| `POST` \| `PUT` \| `PATCH` \| `DELETE`), URL, `bodyType` (`json` \| `form` \| `raw`), `auth` (`none` \| `basic` \| `bearer` \| `api_key`) | response status and body | **Side effect.** Outbound calls go through SSRF protection: private and internal addresses are refused. Never template a secret into the URL. If the request carries any credential (auth block, a secret or credential-named header or query parameter, `user:pass@` or `?api_key=`), the URL's scheme and host must be literal, not templated; otherwise the node fails with `http_request.validation`. |
| `code` | Python source; reads `data`, sets `output` | `output` | Runs only in the sandbox. The sandbox is stopped in production today, so `code` nodes fail there; avoid them in workflows meant for production. |
| `delay` | `duration`, `unit` | — | Pauses the run. Keep deployment routes short: a synchronous call that outlasts the time limit returns `504`. |
| `subworkflow` | per registry | child output | **Side effect**: runs another workflow with everything it reaches. |
| `document`, `table` | per registry | per registry | Read and write organization workspaces. |
| `sticky_note` | text | — | Canvas annotation; never executed. |

## Templates

Reference upstream output as `{{node_id.field}}` with dot paths (`{{gmail_in.payload.headers.Subject}}`).
Templated fields (`input_text`, `query`, `text_template`) see only what they reference.
`if_condition` rules read the direct upstream node's output, and `output_text` falls back to it
when its template is empty. Templates have no filters or escaping. A list or object renders as its raw text form.
