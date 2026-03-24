# CLOSEDLOOP Website

Landing page for ClosedLoop - Local AI Orchestration System

## Project Overview

ClosedLoop is an orchestration layer that makes 14B local models outperform 70B models through RAG, build-green enforcement, and reflection memory. Runs on your GPU. No API bills.

## Features

- **Hero Section**: Bold messaging about local AI orchestration
- **Problem Section**: Highlights issues with current local AI agents
- **Solution Section**: Explains the orchestration layer approach
- **Features Grid**: Showcases key capabilities
- **Cost Comparison**: Table comparing ClosedLoop vs API solutions
- **Pipeline Overview**: Explains the 9-agent architecture
- **Quick Start**: Installation and setup instructions
- **Retro 16-bit Arcade Aesthetic**: CRT effects, pixel styling, neon theme

## Tech Stack

- **HTML5**
- **Tailwind CSS** (via CDN)
- **Google Fonts**: Space Grotesk
- **Material Symbols**: Icon set
- **Custom CSS**: Pixel effects, shadows, CRT overlays

## File Structure

```
closedloop-website/
├── index.html          # Main landing page
├── assets/
│   ├── hero-bg.jpg      # Hero section background image
│   └── gaming-setup.jpg # Feature showcase image
└── README.md           # This file
```

## Local Development

Simply open `index.html` in a web browser. No build process required.

The site uses Tailwind CSS via CDN, so it works out of the box.

## Deployment

This is a static site that can be deployed to any hosting platform:

- Netlify
- Vercel
- GitHub Pages
- Cloudflare Pages
- Or any static file server

## Color Palette

- **Primary**: #e08dff (Purple)
- **Secondary**: #00eefc (Cyan)
- **Tertiary**: #ffdd7c (Yellow/Gold)
- **Error**: #ff6e84 (Red)
- **Background**: #140727 (Deep Purple)
- **Surface**: #140727
- **Surface Variant**: #2e1c4b

## What is ClosedLoop?

ClosedLoop orchestrates 9 specialized AI agents running locally via Ollama. Each agent runs a right-sized model:

- **Complexity Router** (qwen3:4b) - Classifies issues, picks pipeline path
- **Strategist** (qwen3.5:9b) - CTO, analyzes, plans, decomposes
- **Tech Lead** (deepcoder:14b) - Architect, specs, file lists, patterns
- **Local Builder** (deepcoder:14b) - Engineer, writes actual code
- **Reviewer** (glm-4.7-flash) - Quality gate, approve/reject
- **Diff Guardian** (qwen3:4b) - Policy enforcer, mechanical checklist
- **Visual Reviewer** (qwen3-vl:8b) - UI/UX auditor, screenshot analysis
- **Sentinel** (deepseek-r1:8b) - DevOps, CI/CD, security scans
- **Deployer** (qwen3:8b) - Infrastructure, deployment execution

## Key Features

- **RAG-Grounded Code Generation**: Queries AST-enhanced index before generating code
- **Build-Green Loop**: Code doesn't leave builder until build passes
- **Reflection Memory**: Every rejection saves to `.reflections/{component}.md`
- **Three-Way Complexity Router**: Routes to zero-shot, local, or remote architect
- **Diff Guardian**: Mechanical policy gate with objective checklist
- **Communicative Dehallucination**: Builder lists assumptions before generating

## Cost Comparison

| Approach | Monthly Cost | Privacy | Offline | Unlimited |
|----------|--------------|----------|----------|-----------|
| GPT-4 API | $50-500+ | ❌ Code sent to OpenAI | ❌ | ❌ Rate limited |
| Claude API | $50-300+ | ❌ Code sent to Anthropic | ❌ | ❌ Rate limited |
| GitHub Copilot | $19/user | ❌ Code sent to GitHub | ❌ | ⚠️ Fair use limits |
| **ClosedLoop** | **~$0** | **✅ Fully local** | **✅ Yes** | **✅ Unlimited** |

One-time cost: GPU that can run 14B+ models (RTX 3060 12GB ~$200 used, RTX 4060 Ti 16GB ~$400)

## Repository

Main repository: https://github.com/jeremiahdingal/closedloop

## License

MIT License - Open Source
