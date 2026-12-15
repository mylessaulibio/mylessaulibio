I help teams make sure their AI agents can actually be stopped, and I measure what happens after the stop.

This work is for the calm in the tsunami.

## Start here

Work through these in order.

1. **[Stop Authority Kit](https://github.com/mylessaulibio/stop-authority-kit)** is a checklist field guide for owners: who can stop the agent, and how fast?

2. **[Stop Authority Skills](https://github.com/mylessaulibio/stop-authority-skills)** is for operators. It has six skills: stop owner card, blast-radius scan, pre-action permission gate, agent stop runbook, stop drill, and temptation test.

3. **[Stop Test Harness](https://github.com/mylessaulibio/stop-test-harness)** is a timed two-step stop test with notional agents. It reports three numbers: time to last action, actions after the stop, and actions that cannot be undone.

4. **[stop-authority](https://github.com/mylessaulibio/stop-authority)** is a Python package for engineers: a post-stop audit, a fail-closed guard, and a blast radius scan. Install it with:

   ```bash
   pip install stop-authority
   ```

5. **[Agent Incident Ledger](https://github.com/mylessaulibio/agent-incident-ledger)** is a public list of real agent failures, each scored on the same three numbers.

More tools:

- **[undo-catalog](https://github.com/mylessaulibio/undo-catalog)** is a sourced field guide to which AI agent actions can be undone, with a vendor docs link on every row.
- **[stop-probes](https://github.com/mylessaulibio/stop-probes)** has runnable stop tests for agent frameworks, using notional tools and scripted offline models.
- **[mcp-stop-check](https://github.com/mylessaulibio/mcp-stop-check)** cancels a slow MCP tool call and counts what the server still does after the stop order.

## The three numbers

> 1. **Time to last action.** How long from the stop order until the agent's last action.
> 2. **Actions after the stop.** How many actions finished after you told it to stop.
> 3. **Actions that cannot be undone.** What has no rollback, such as sent mail, spent money, or deleted data.

The harness counts these on notional runs. The ledger scores real, sourced incidents the same way, and writes "not reported" when a source does not say.

## Check your own agent privately

The [Brake Drill](https://killswitch.aihabits.ai/?utm_source=github&utm_medium=profile&utm_campaign=start-here) is a short self-check you can run on your own.

Writing and notes: [aihabits.ai](https://aihabits.ai) · [Live AI Operations on Substack](https://clarityarchitecture.substack.com/)
