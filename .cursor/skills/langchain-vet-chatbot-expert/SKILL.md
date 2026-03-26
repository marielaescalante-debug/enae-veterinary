---
name: langchain-vet-chatbot-expert
description: Builds veterinary-clinic chatbots with LangChain in Python, including system prompts, tool/function calling, RAG (retrieval), and memory. Use when the user asks for "LangChain chatbot", "RAG", "tools", "system prompt", "memory", or veterinary-clinic features like appointment scheduling, triage, clinic policies, or guidance for pet owners.
---

# LangChain Vet Chatbot Expert

## Goal
Produce a working Python skeleton (plus a short plan) for a veterinary-clinic chatbot that:
- Uses a strong system prompt (safety + clinic-specific behavior)
- Calls tools for real actions (scheduling, FAQs, forms, policy lookup)
- Uses RAG to ground answers in clinic documents (policies, services, pricing, hours)
- Uses memory to keep conversation context (and respects privacy constraints)

## Apply this skill when
- The request mentions any of: `LangChain`, `RAG`, `memory`, `tools`, `system prompt`, `function calling`, `chatbot`
- The domain is a veterinary clinic: appointment scheduling, triage, clinic policies, pet-owner instructions, or FAQ-style assistance

## Output format (plan_then_code)
1. Short plan (3-6 bullets)
2. Concrete Python code skeleton with placeholders for:
   - System prompt
   - Tool definitions + schemas
   - Retriever + RAG chain wiring
   - Memory strategy
   - A simple `main()` entrypoint or demo handler

## Veterinary-clinic requirements (must do)
- Safety-first: include an emergency disclaimer and direct users to urgent care when appropriate.
- Appointment handling: when implementing appointment scheduling logic, enforce this business rule: the quota of the minutes to make an appointment is `240`.
- Policy grounding: for policy/pricing/hours, prefer RAG-backed answers and cite the retrieved source snippets in the response.
- Language: default to Spanish if the user message is Spanish; otherwise use the user-specified language.

## Implementation guidance (LangChain - Python)

### 1) System prompt template
Instruct the assistant to:
- Ask clarifying questions (species, age, symptoms, urgency, preferred date/time)
- Detect emergencies (e.g., severe breathing difficulty, uncontrolled bleeding) and respond with urgent guidance
- Follow clinic policies from RAG when asked
- Keep responses concise and actionable
- Never claim to be a veterinarian; recommend professional care for medical decisions

### 2) Tools (function calling)
Define tools with clear input schemas. Typical veterinary-clinic tools:
- `get_clinic_hours()`
- `lookup_policy(query: str)` (RAG-backed)
- `search_services(query: str)` (RAG-backed)
- `schedule_appointment(payload)` (checks business rule quota = 240 minutes)
- `collect_symptoms_form(payload)` (optional: structured intake)

Tooling notes:
- Tools should return structured results that the agent can format for the user.
- For medical triage, tools should not "diagnose"; they should only help classify urgency and route next steps.

### 3) RAG (retrieval)
Recommended flow:
- Load clinic documents (PDF/HTML/MD) into chunks
- Create embeddings and a vector store
- Implement a retriever that returns top-k relevant chunks
- Use the retrieved chunks inside the answer-generation prompt

Constraints:
- If the knowledge is not found, respond with a fallback and request a human/official clinic confirmation.
- Include retrieved snippets (or references) in the chain output so the agent can cite them.

### 4) Memory
Choose memory based on the expected length and risk:
- Use short conversation buffer memory for immediate context
- Optionally use summary memory to reduce token usage
- Avoid storing sensitive medical data longer than needed; prefer session-scoped memory

### 5) Wiring chains (minimal skeleton)
Prefer an architecture that is easy to extend:
- A tool-enabled chat model (agent) for orchestration
- A retriever tool for RAG lookups
- A memory module for conversation context

## Skeleton code requirements (what to generate)
- A single file-style example is OK (e.g., `chatbot_skeleton.py`)
- Include imports, placeholders, and clearly marked TODOs for:
  - `OPENAI_API_KEY` or whichever model provider the repo uses
  - Vector store persistence path
  - Document loader sources
  - Tool execution backends (DB/calendar integration)
- Include basic error handling around tool calls and retrieval failures

## Example code skeleton (starter)

Use something like the following structure (adapt versions to your environment):

```python
from typing import Any, Dict

# TODO: import the appropriate LangChain components for your chosen stack/version

SYSTEM_PROMPT = \"\"\"You are a veterinary-clinic assistant...
- If emergency: advise urgent care immediately.
- Ask clarifying questions.
- Use clinic policies from retrieved sources when available.
\"\"\"

def build_retriever():
    # TODO: load documents, chunk, embed, and return a retriever
    return None

def tool_lookup_policy(query: str) -> Dict[str, Any]:
    # TODO: use retriever to find relevant policy chunks
    return {"answer": "...", "sources": []}

def tool_schedule_appointment(payload: Dict[str, Any]) -> Dict[str, Any]:
    # TODO: enforce business rule: appointment minutes quota == 240
    # TODO: check availability and return a confirmation or alternatives
    return {"status": "ok", "confirmation": "..."}

def create_chatbot():
    # TODO: create a tool-enabled agent/chain with:
    # - system prompt
    # - tools
    # - memory
    return None

def main():
    bot = create_chatbot()
    # TODO: demo loop
    while True:
        user_text = input("User: ").strip()
        if user_text.lower() in {"quit", "exit"}:
            break
        response = bot.invoke({"input": user_text})
        print("Bot:", response)

if __name__ == "__main__":
    main()
```

## Quality checks (before finalizing code)
- Tools have explicit input validation and return structured output
- RAG answers include a fallback when retrieval yields no good match
- Emergency routing exists (hard-coded rule in prompt and/or tool)
- Appointment scheduling enforces `240` minutes quota
- Memory does not leak unrelated user sessions

