# Namedrop MCP server

Namedrop checks whether AI engines (ChatGPT, Perplexity, Gemini, Claude, Google AI Mode and Google AI Overviews) name and cite a brand when asked the questions its buyers ask. It also audits one web page for how easy it is for AI engines to read, trust and quote.

This repository is the public home of the Namedrop MCP server's documentation. The server itself is hosted; there is nothing to install.

- **Endpoint:** `https://namedrop.coreaex.com/mcp` (streamable HTTP)
- **MCP Registry:** `com.coreaex/namedrop`
- **Full documentation for agents:** https://namedrop.coreaex.com/docs/agents
- **Adding Namedrop to a platform or catalog:** https://namedrop.coreaex.com/docs/integrate (listing copy, logos, sign-in details, 100 test credits on request)
- **Plain-text summary:** https://namedrop.coreaex.com/llms.txt
- **Product:** https://namedrop.coreaex.com

## Connect

| | |
|---|---|
| Sign-in | OAuth 2.1 with PKCE (S256), on behalf of a person with a Namedrop account. The person signs in and clicks **Allow**. |
| Client registration | Dynamic client registration at `/oauth/register`, or a client metadata document (your `client_id` is the https address of the document). No setup on our side. |
| Discovery | `https://namedrop.coreaex.com/.well-known/oauth-protected-resource` and `https://namedrop.coreaex.com/.well-known/oauth-authorization-server` |
| Fixed key | A person can create an API key in the app (**Credits & usage**, **Account**) for tools that send `Authorization: Bearer <key>`. |

In Claude: add a custom connector with the endpoint above, sign in, and click **Allow**.

New accounts get 25 free credits; no card is needed.

## Tools

The tool list is returned after sign-in.

| Tool | What it does | Cost |
|---|---|---|
| `get_account` | Credits left, prices and spending limits. | Free |
| `estimate_check_cost` | Prices a check, or a rerun with `rerun_of`, without running it. Returns a `plan_key`. | Free |
| `run_check` | Asks buyer questions on the chosen engines and reports whether the brand is named and cited. | Credits |
| `get_check` | Results of a check: named and cited share per question and engine, share against competitors, most cited sources. | Free |
| `get_answer` | The full text one engine gave for one question, with the brands named and sources cited. | Free |
| `rerun_check` | Asks a saved check again, 20% off, and compares with the earlier run. | Credits |
| `list_checks` | Recent checks, optionally for one project. | Free |
| `run_page_audit` | Scores one public page out of 100 with a prioritised fix list. Pass `reaudit_of` (an earlier audit of the same page) to check a fix at the repeat price. | 5 credits, 4 again |
| `get_page_audit` | Reads a saved audit. | Free |
| `list_projects` | Projects and their trend. | Free |
| `list_actions` | A project's next steps, built by fixed rules from its runs and audits, with the answers behind each. | Free |
| `schedule_check` | Sets a finished check to run again every week or month at the repeat price, with results emailed to the person. `credits_per_run` must match the current price. | Credits per run |
| `list_schedules` | Scheduled checks: cadence, price per run, next and last run, status. | Free |
| `change_schedule` | Pauses, resumes (at the current price) or deletes a schedule. | Free |
| `create_project` | Creates a project for one client or brand. | Free |

Credits per answer: ChatGPT 1, Perplexity 1, Gemini 2, Claude 2, Google AI Mode 1, Google AI Overview 1. Repeat asks cost 20% less, and answers that fail are refunded. Prices can change; `get_account` always returns the current ones.

## Spending rules

- **Price first.** Call `estimate_check_cost` and tell the person the price before any run that costs more than a few credits.
- **Per-call limit.** One call may spend up to 60 credits. Above that, nothing is spent and the error gives the price; call again with `max_credits` once the person has agreed. No call can spend more than 300 credits.
- **Country plan.** Pass the estimate's `plan_key` as `expected_plan_key`. If the plan changed, nothing is spent.
- **Retries.** A running check returns a `check_id`: poll `get_check` instead of running it again. For audits, reuse the same `request_id`.
- **Rate.** About 90 calls a minute per account.

## Workflows

**First check:** `get_account` → write 5 to 10 buyer questions, most without the brand name → `estimate_check_cost` (ChatGPT and Perplexity, 3 asks) → tell the person the price → `create_project` → `run_check` → `get_check` until done. Report counts with the number of answers behind them.

**Weekly monitoring:** after a first check, `estimate_check_cost` with `rerun_of` → tell the person the price per run and per month → `schedule_check` with `credits_per_run` set to that price. Namedrop runs it and emails the results. Each week, `list_schedules` → `get_check` on the latest run → report what changed, treating a one-answer move as noise.

**From results to work:** `list_actions` → read the answers behind an action with `get_answer` before recommending anything. Actions are ordered easiest first, from fixes on the brand's own pages to work that needs other sites. Marking an action done happens in the web app.

## Support

Questions and problems: open an issue in this repository.

Namedrop is made by [CoreAEX](https://coreaex.com).
