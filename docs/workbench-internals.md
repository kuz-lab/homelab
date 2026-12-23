# How Workbench works

[AI agents](ai-agents.md) · [What Workbench does](workbench.md) · [Overview](../README.md)

```mermaid
flowchart TB
    Sources["Documents, reports,<br/>connected services"] --> Jobs["Recurring jobs"]
    Website["Private website"] --> Queue["Assignment queue"]
    Dot["Dot<br/>(chat assistant)"] --> Queue
    Jobs -->|"prepared input"| Models["AI models"]
    Queue --> Models
    Models --> Results["Saved results"]
    Models -->|"proposed change"| Checks["Checks in code"]
    Checks -->|"accepted"| Apps["Paperless, Actual Budget, …"]
    Results --> Website
```

## From proposal to change

A model never writes to an application itself. Every job that can change something follows the same steps:

1. Prepare the input, for example the text of one document.
2. Ask the model for a proposal in a fixed format.
3. Check the proposal, and that the source has not changed in the meantime.
4. Apply it, or leave it for review.
5. Read back what was saved.

## Assignments

An assignment is saved on the server before a model starts, so it does not depend on an open browser. Larger ones can be split between several agents: one plans, others work on their parts, and a final step combines the results.

## Dot as a conversational entry point

Dot is a conversational assistant connected to Workbench. It can start an assignment, check progress and return the result, even when the Mac is switched off. The connection is outbound only and offers a fixed set of actions, without access to the infrastructure.

## Interruptions

If a connection drops, the original request is looked up before anything is sent again. A job with an unclear outcome is held and reported instead of being repeated.
