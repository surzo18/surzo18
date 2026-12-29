# Running AI agents on my own infrastructure

[Back to my profile](README.md)

I started running Hermes to understand what happens between asking an agent a question and getting a useful result. Running local models alongside hosted providers made it possible to experiment with routing, context size and cost.

This is a design note from my personal lab. It describes the decisions I make when configuring agents. The diagram is a simplified example, and the examples below use no client data.

## Which model should handle a task?

```mermaid
flowchart TD
    Task[Task and context] --> Policy{Can the data leave the network?}
    Policy -->|No| Local[Local model via Ollama]
    Policy -->|Yes| Route{What does the task need?}
    Route -->|Summarize context| Small[Auxiliary model]
    Route -->|Reason across files| Main[Primary model]
    Local --> Check[Validate the result]
    Small --> Check
    Main --> Check
    Check --> Review[Human review]
```

A privacy constraint comes first. If a task must stay local, a hosted fallback would break that constraint. For eligible tasks, I can route a short summary to a smaller model and reserve a stronger model for changes that span several parts of a codebase.

## Where the tokens go

I use a self-hosted Langfuse instance to inspect token usage and cost by feature. Suppose a refactor needs three attempts. A cheap first call can hide the expense of sending the same source files back on every retry.

| Question | What I inspect | Change to evaluate |
|---|---|---|
| Is the same context sent repeatedly? | Input tokens and repeated prompt sections | Keep stable instructions together and evaluate prompt caching. |
| Is the agent carrying too much history? | Tool responses and accumulated conversation length | Summarize older context while preserving requirements and failing tests. |
| Is a small model producing extra work? | Retries and corrections before acceptance | Route the difficult step to a stronger model. |
| What happens during a provider outage? | Failure reason and the task’s data policy | Use an allowed fallback or stop with an explicit error. |

For a useful comparison I keep the task and acceptance checks fixed. I count the whole run, including failed attempts, and check that the final patch still passes review.

## Working in an unfamiliar codebase

1. **Map the request path.** Start with a concrete user action and follow it from entry point to persistence. Ask for file references that I can inspect.
2. **Reproduce the behavior.** Write a regression test that fails for the same reason as the reported issue.
3. **Constrain the change.** Put project conventions in context, provide only the tools needed for the task and separate investigation from implementation when useful.
4. **Review the result.** Inspect the diff, run relevant tests and check backward compatibility. I own the decision to release.

## Product work

I’ve also delivered an LLM-powered Telegram chatbot. For application integrations I use structured outputs when the next step expects data, tool calls when the model needs an operation and retrieval when the answer depends on a specific knowledge base. Those choices can be made independently.
