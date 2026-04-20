# Setup Guide

## Global Installation

```bash
# OpenCode, Hermes
cp -r skills/docker-optimizer ~/.config/opencode/skills/

# Claude Code, OpenClaw, Cline, Kilo
cp -r skills/docker-optimizer ~/.claude/skills/

# Project-local
cp -r skills/docker-optimizer ./.opencode/skills/
```

## Verification

Ask your AI agent: "How do I optimize a Dockerfile?"

Expected response should include multi-stage builds, layer caching, security tips.

## Configuration

No configuration required. Skill works out of the box.

## Updating

```bash
cd docker-optimizer
git pull
cp -r skills/* ~/.config/opencode/skills/
```
