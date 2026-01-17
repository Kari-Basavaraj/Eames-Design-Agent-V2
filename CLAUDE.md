# Project Context: Eames Design Agent V2

## What is Eames?

Eames is an **Autonomous Product Design Agent** that handles the complete product design lifecycle from Discovery to Delivery, outputting production-ready code.

Named after Charles & Ray Eames, pioneers who believed "Design is a plan for arranging elements in such a way as best to accomplish a particular purpose."

## Project History

### V1.0 (Sunset January 17, 2026)
- Built on Dexter architecture + Claude Agent SDK
- Learned valuable lessons about architectural integration
- See: https://github.com/Kari-Basavaraj/eames-design-agent/blob/main/EAMES_1.0_SUNSET.md

### V2.0 (Current - Fresh Start)
- SDK-first architecture from day one
- Clean, purpose-built for product design
- Proper SDLC and product management

## Technical Stack

### Core
- **Runtime**: Bun (TypeScript on-the-fly)
- **AI SDK**: Claude Agent SDK (@anthropic-ai/claude-agent-sdk)
- **Model**: Claude Opus 4.5 / Sonnet 4.5
- **TUI**: Ink (React for terminal)

### Tools
- **MCP**: Model Context Protocol for design tools
- **Testing**: Bun test framework
- **Version Control**: Git

## Architecture Principles

### 1. SDK-First
- Let Claude Agent SDK handle orchestration
- Don't wrap, don't replace - extend via official APIs
- Use SDK hooks for UI updates

### 2. Performance Requirements
- MCP server startup: < 500ms
- First response: < 2 seconds  
- Tool calls: < 1 second each
- No artificial delays

### 3. Clean Abstractions
- **TUI**: Display only, no business logic
- **MCP**: Tools only, no orchestration
- **SDK**: Everything else

### 4. Single Source of Truth
- One orchestrator (SDK)
- One state system (SDK messages)
- One tool system (MCP)

## Current Focus

🎯 **Phase: Planning & Architecture**

Creating comprehensive planning documents following proper SDLC:
- Master PRD
- Technical Architecture Document
- Sprint Planning
- User Stories with Acceptance Criteria

## Key Learnings from V1.0

### What Worked ✅
- Beautiful TUI with Ink
- Comprehensive testing
- Good documentation structure
- Design research tools concept

### What Didn't Work ❌
- Dual orchestrators (Dexter + SDK)
- MCP performance issues (30+ sec)
- Tool system incompatibility
- Architectural complexity

### Improvements for V2.0 ✨
- Start with SDK, not around SDK
- Fast MCP server (< 500ms)
- Clean separation of concerns
- Performance-first approach

---

**Remember**: This is a fresh start. We're building the right way from day one with proper planning, clean architecture, and performance-first approach.
