# Eames Design Agent V2 🚀

**Version:** 2.0.0-alpha  
**Status:** Active Development  
**Started:** January 17, 2026

> Named after Charles & Ray Eames: "Design is a plan for arranging elements in such a way as best to accomplish a particular purpose."

## Vision

**Autonomous Product Design Agent** that handles the complete product design lifecycle from Discovery to Delivery, outputting production-ready code.

Built SDK-first on Claude Agent SDK with blazing-fast MCP tools for design research.

## Why V2?

Eames V1.0 taught us that merging two different architectures (Dexter + Claude SDK) creates unnecessary complexity. V2 starts fresh with SDK-first design from day one.

See [V1.0 Sunset Document](https://github.com/Kari-Basavaraj/eames-design-agent/blob/main/EAMES_1.0_SUNSET.md) for complete learnings.

## Architecture

```
┌─────────────────────────────────────────────────┐
│         EAMES V2 ARCHITECTURE                   │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌────────────────────────────────────────┐    │
│  │    CLAUDE AGENT SDK (Core)             │    │
│  │  • File Operations                     │    │
│  │  • Session Management                  │    │
│  │  • Built-in Tools                      │    │
│  │  • Streaming                           │    │
│  └─────────────┬──────────────────────────┘    │
│                │                                │
│                ▼                                │
│  ┌────────────────────────────────────────┐    │
│  │    EAMES MCP SERVER (< 500ms)          │    │
│  │  • Market Research                     │    │
│  │  • Competitor Analysis                 │    │
│  │  • PRD Generation                      │    │
│  │  • Persona Creation                    │    │
│  └─────────────┬──────────────────────────┘    │
│                │                                │
│                ▼                                │
│  ┌────────────────────────────────────────┐    │
│  │    EAMES TUI (Ink/React)               │    │
│  │  • SDK Message Display                 │    │
│  │  • Phase Visualization                 │    │
│  │  • Progress Streaming                  │    │
│  └────────────────────────────────────────┘    │
│                                                 │
└─────────────────────────────────────────────────┘
```

## Core Principles

1. **SDK-First**: Let Claude Agent SDK handle orchestration
2. **Performance**: < 2 second first response, < 500ms MCP startup
3. **Clean Architecture**: Single orchestrator, single tool system
4. **Test-Driven**: 90%+ coverage, comprehensive testing
5. **Proper SDLC**: PRDs, user stories, acceptance criteria before code

## Project Status

🏗️ **Phase: Planning & Architecture**

### Current Sprint: Foundation Planning

- [ ] Product Requirements Document (PRD)
- [ ] Technical Architecture Document (TAD)
- [ ] API Design Document
- [ ] Sprint Planning (5 sprints planned)
- [ ] Development Environment Setup

### Next Steps

1. **Week 1**: Complete planning documents
2. **Week 2**: SDK scaffold + minimal TUI
3. **Week 3**: Fast MCP server for design tools
4. **Week 4**: Enhanced UI with phase visualization
5. **Week 5**: Polish and documentation

## Repository Structure

```
Eames-Design-Agent-V2/
├── docs/              # Technical documentation
├── planning/          # PRDs, user stories, sprint plans
├── src/               # Source code (coming soon)
├── tests/             # Test suites
├── CLAUDE.md          # Project context for Claude
└── README.md          # This file
```

## Prerequisites

- [Bun](https://bun.sh) v1.0+
- [Anthropic API Key](https://console.anthropic.com)
- Node.js 18+ (for MCP compatibility)

## Installation

```bash
# Clone
git clone https://github.com/Kari-Basavaraj/Eames-Design-Agent-V2.git
cd Eames-Design-Agent-V2

# Install dependencies (when available)
bun install

# Run (when implemented)
bun start
```

## Development Approach

### Phase 1: Planning (Current)
- Write comprehensive PRDs
- Design clean architecture
- Plan sprints with clear deliverables

### Phase 2: Foundation
- Minimal Claude Agent SDK wrapper
- Basic TUI
- File operations working

### Phase 3: Fast MCP Server
- Design tools with < 500ms startup
- Market research capabilities
- Performance benchmarks

### Phase 4: Enhanced UI
- Phase visualization via SDK hooks
- Progress streaming
- Tool execution display

### Phase 5: Polish
- CLAUDE.md integration
- Skills templates
- Comprehensive docs

## Contributing

Not accepting contributions yet - project in early planning phase.

Watch this space for contribution guidelines!

## License

MIT

## Author

Basavaraj KM

## Acknowledgments

- **Virat Singh & Dexter**: Foundation and inspiration
- **Anthropic**: Claude Agent SDK
- **Open Source Community**: Ink, Bun, and more

---

**Status**: 🏗️ Active Planning  
**Next Milestone**: Complete Planning Documents (Week 1)  
**Target Beta**: February 15, 2026  
**Target Stable**: March 1, 2026
