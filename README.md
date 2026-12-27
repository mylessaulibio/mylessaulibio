# Myles Saulibio

I help teams make sure their AI agents can actually be stopped, and I measure what happens after the stop.

This work is for the calm in the tsunami.

## Start here

**You pressed STOP. Did your AI agent stop?** Pick the door that fits you.

| I want to... | Go here |
| --- | --- |
| Run a 30-second check in Python | [`pip install stop-authority`](https://github.com/mylessaulibio/stop-authority) |
| Check my own setup in about 60 seconds, no install | [Brake Drill self-check](https://killswitch.aihabits.ai/?utm_source=github&utm_medium=profile&utm_campaign=start-here) |
| Read the writing behind the method | [aihabits.ai](https://aihabits.ai) |

### 1. Install the package

```bash
pip install stop-authority
```

Save this as `quickstart.py` and run `python quickstart.py`:

```python
from stop_authority import StopAuthority

sa = StopAuthority("support-bot", stop_owner="Jordan Lee", allow=["read_ticket"])
print("before stop:", sa.guard("read_ticket").allowed)
sa.kill(by="anyone", reason="stop drill")
print("after stop: ", sa.guard("read_ticket").allowed)
```

Output:

```
before stop: True
after stop:  False
```

Anyone can pull the stop. Only the named stop owner can lift it. Needs Python 3.10 or newer.

### 2. Take the Brake Drill

The [Brake Drill](https://killswitch.aihabits.ai/?utm_source=github&utm_medium=profile&utm_campaign=start-here) is a free self-check: 10 questions, about 60 seconds, no email needed. You get your band, your biggest gap and three next steps. It is a self-check, not an audit.

### 3. Read the writing

[aihabits.ai](https://aihabits.ai) has the notes and essays. Longer pieces are on [Live AI Operations on Substack](https://clarityarchitecture.substack.com/).

## The Stop Authority repos

| Repo | What it is | Start with |
| --- | --- | --- |
| [stop-authority](https://github.com/mylessaulibio/stop-authority) | Python package for engineers: a post-stop audit, a fail-closed guard, a pre-call cost cap and a blast radius scan. MIT. | `pip install stop-authority` |
| [stop-authority-kit](https://github.com/mylessaulibio/stop-authority-kit) | Free kit for owners: who can stop your AI agent, and how fast? Checklist, stop owner card, drill log. Nothing to install. | The filled-in worked example |
| [stop-authority-skills](https://github.com/mylessaulibio/stop-authority-skills) | Six short skills for operators: stop owner card, blast radius scan, pre-action permission gate, agent stop runbook, stop drill and temptation test. | The "Start here if..." table |
| [stop-test-harness](https://github.com/mylessaulibio/stop-test-harness) | A timed sandbox Stop Test on notional agents. Counts time to last action, actions after the stop, and actions that cannot be undone. | `stop-test run --agent email --mode deterministic --runs 5` |
| [agent-incident-ledger](https://github.com/mylessaulibio/agent-incident-ledger) | A public list of real AI agent failures, each scored on the same three numbers, with sources. Says "not reported" when a source does not say. | `data/incidents.csv` |
| [mcp-stop-check](https://github.com/mylessaulibio/mcp-stop-check) | Cancels a slow MCP tool call and counts what the server still does after the stop. | Its 60-second quick start |
| [stop-probes](https://github.com/mylessaulibio/stop-probes) | Runnable stop tests for real agent framework code (LangGraph, OpenAI Agents SDK, AutoGen). Notional tools, scripted offline models, no API keys. | `stop-probes run --framework langgraph --runs 1` |
| [undo-catalog](https://github.com/mylessaulibio/undo-catalog) | A sourced field guide to which AI agent actions can be undone, and how, with a vendor docs link on every row. | `data/actions.csv` |

## The three numbers

> 1. **Time to last action.** How long from the stop order until the agent's last action.
> 2. **Actions after the stop.** How many actions finished after you told it to stop.
> 3. **Actions that cannot be undone.** What has no rollback, such as sent mail, spent money, or deleted data.

The harness counts these on notional runs. The ledger scores real, sourced incidents the same way, and writes "not reported" when a source does not say.

## Questions or feedback?

Use [aihabits.ai/contact](https://aihabits.ai/contact.html) or open an issue on the repo you were using.
