---
name: "chat-ui-builder"
description: "Use when the user asks to build frontends for LLM/RAG/agent apps — streaming chat UIs, citations, tool-call rendering, markdown/code blocks, file upload, voice, or multi-turn state management."
---

# Chat UI Builder

## Overview
Ship the user-facing half of GenAI products. Focuses on streaming UX, grounding transparency, and agentic interaction patterns.

## Core Competencies

### 1. Streaming
- SSE vs WebSocket vs HTTP chunked
- Token-by-token rendering without layout thrash
- Backpressure and cancel / abort
- Partial JSON streaming (tool args, structured output)
- Vercel AI SDK, LangChain.js, assistant-ui, CopilotKit

### 2. Chat State
- Message model: role, content, parts (text/tool/image), metadata
- Multi-turn history management and truncation
- Branching / regenerate / edit-and-resend
- Optimistic UI and retry
- Persistence (IndexedDB, server, resumable streams)

### 3. Rich Rendering
- Markdown with safe HTML sanitization
- Code blocks with syntax highlighting and copy
- LaTeX / math
- Mermaid / diagrams
- Tables, images, file previews

### 4. RAG-Specific UX
- Inline citations with hover previews
- Source panel and click-through
- Confidence / grounding indicators
- "No answer" / low-confidence states
- Follow-up suggestions

### 5. Agent / Tool UX
- Tool-call cards (pending, running, result, error)
- Reasoning / thinking disclosure (collapsible)
- Human-in-the-loop approval steps
- Multi-step plan visualization
- Artifact / canvas side panels

### 6. Multi-modal Input
- File upload with progress, preview, and parse status
- Image paste / drag-drop
- Voice input (Web Speech, Whisper) and TTS output
- Camera / screenshot capture

### 7. Accessibility & i18n
- Keyboard navigation, ARIA live regions for streaming
- Screen reader friendly tool-call announcements
- RTL layouts
- Reduced-motion support

### 8. Performance
- Virtualized message lists for long chats
- Memoization of rendered markdown
- Lazy-loaded heavy renderers (mermaid, KaTeX)
- Smooth auto-scroll with user-scroll-up detection

### 9. Stacks
- Next.js + Vercel AI SDK (most common)
- React + assistant-ui / CopilotKit
- SvelteKit, SolidStart
- Mobile: React Native, Flutter (streaming gotchas)
- Chainlit / Streamlit / Gradio for internal tools

## Anti-patterns
- Re-rendering the whole transcript on each token
- No cancel button on a running stream
- Citations that don't link anywhere
- Hiding tool calls entirely — users lose trust
- Blocking the UI until the full response arrives
