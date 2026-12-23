# Workbench — what it does

Workbench is an AI agent harness built for this lab: a server that runs recurring jobs with AI models and keeps their results.

[AI agents](ai-agents.md) · [How Workbench works](workbench-internals.md) · [Overview](../README.md)

| Job | What happens |
| --- | --- |
| **Documents** | New documents in Paperless-ngx get a suggested title, tags and type. Clear cases are applied; uncertain ones wait for review. |
| **Receipts** | Two models read each receipt independently. Code compares the readings and looks for the matching bank transaction. |
| **Budget** | A weekly review points out unusual changes. |
| **Research** | Products, prices and vacancies are compared, with sources and dates. |
| **Release notes** | New application versions are checked for breaking changes before an [update](maintenance-and-security.md#updates). |
| **Documentation** | Project documentation is checked for outdated statements and broken links. |

Jobs that only collect or calculate, such as device availability, run without a model.
