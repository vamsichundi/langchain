# Middleware Overview

Middleware provides a way to more tightly control what happens inside the agent. It is useful for the following:

- **Observability:** Tracking agent behavior with logging, analytics, and debugging.
- **Transformation:** Modifying prompts, tool selection, and output formatting.
- **Control Flow:** Adding retries, fallbacks, and early termination logic.
- **Safety & Governance:** Applying rate limits, guardrails, and PII detection.


Middleware exposes hooks before and after each of those steps:
<img width="500" height="560" alt="image" src="https://github.com/user-attachments/assets/c5b77af6-fe08-482c-a898-0cc4406466c1" />

# Prebuilt Middleware

LangChain provides prebuilt middleware for common use cases. Each middleware is production-ready and configurable for your specific needs.

| Key | Name |
| --- | --- |
| Tool Error | `ToolErrorMiddleware` |
| Tool Retry | `ToolRetryMiddleware` |
