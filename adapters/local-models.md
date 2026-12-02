# Local model setup

Targeted documentation check: 2026-12-02. Previous full review: 2026-11-18.

## Basic install

Before loading a long profile or tool history, run `ollama ps` and check the active model’s `CONTEXT` and `PROCESSOR` columns. Ollama recommends at least 64,000 tokens for long-context agent work. A larger context requires more memory, and the default depends on available VRAM. [Ollama context length](https://docs.ollama.com/context-length)

1. Choose a local model runtime and host. A practical documented combination is Ollama for inference plus Open WebUI for the interface, memory, Notes and tool connections.
2. Load the [coach persona](../persona/PERSONA.md) as a system instruction or durable workspace instruction.
3. Add the relevant Open Wayfinder `SKILL.md` files as host-supported skills or knowledge, then start with: “Help me set up Open Wayfinder. Start with one question.”
4. Keep `soul.md` and logs in private local storage. Back them up securely if they matter to you.
5. If the model has no reliable file tool, paste only the context you want it to use and copy approved updates back manually.

## Read/write, memory and MCP

For an OAuth 2.1 MCP tool, an administrator registers the server and each user authorizes their own account. Complete the authorization in the same browser session that started it. A server listing alone establishes neither a personal connection nor write access. [Open WebUI MCP](https://docs.openwebui.com/features/extensibility/mcp/)

Ollama supports tool calling on compatible models, but model quality determines whether calls are formed correctly. Open WebUI supplies built-in memory and persistent Notes when enabled; with native function calling, a capable model can search, create and update Notes. Treat that as a host database, not as an automatic write to your Markdown vault.

Open WebUI v0.6.31+ documents native MCP over Streamable HTTP. MCP setup is administrator-only; stdio and SSE servers require a proxy. Tools can execute code or change external systems, so review the server, permissions and every irreversible action.

A “local” setup is not fully local if you connect a cloud model, web search, telemetry or an external MCP service. Check network behavior and storage before putting sensitive records into it.

Current authority: [Ollama tool calling](https://docs.ollama.com/capabilities/tool-calling), [Open WebUI essentials](https://docs.openwebui.com/getting-started/essentials/), [MCP](https://docs.openwebui.com/features/extensibility/mcp/), [memory](https://docs.openwebui.com/features/chat-conversations/memory/), and [Notes](https://docs.openwebui.com/features/notes/).

For local-only inference, set `OLLAMA_NO_CLOUD=1`, restart Ollama and check its log for `Ollama cloud disabled: true`. This disables Ollama cloud models and web search. Check Open WebUI’s external connections separately. [Ollama local FAQ](https://docs.ollama.com/faq)

## Scheduling

Scheduled runs follow the user's chat memory settings. With memory enabled, a run can use memory tools. With Memory System Context enabled, stored memories can also enter the prompt. Check these settings before using one local account for personal coaching and business briefings. [Open WebUI Automations](https://docs.openwebui.com/features/chat-conversations/chat-features/automations/)

Open WebUI can run recurring check-ins with its built-in Automations. The instance must enable Automations and ordinary users need the Automations permission. Each run creates a chat using the chosen model and its tools. [Automations](https://docs.openwebui.com/features/chat-conversations/chat-features/automations/) In User Menu → Automations, choose the model, enter a check-in prompt and set the schedule. Use Run Now to check the resulting chat.

In the automation editor, open **Activity**, select a run marked **Ran** or **Failed**, and inspect its chat to verify the result. [Run history](https://docs.openwebui.com/features/chat-conversations/chat-features/automations/)

**Manual ritual:** Open a conversation for morning and evening check-ins.

**Verification:** Documentation reviewed 2026-11-18. No specific hardware, model, Open WebUI version, memory write, MCP tool or scheduler has been end-to-end tested.
