# Agentic Knowledge Base

A knowledge base designed to be used with [Obsidian](https://obsidian.md/), featuring AI-assisted content creation and organization.

> NB! This is a base template, for maintaining actual knowledge base please fork this repository first

## Overview

This project organizes knowledge as a collection of Markdown files categorized in folders. It supports collaborative brainstorming between humans and AI agents, with explicit human approval required before changes are finalized.

## Folder Structure

| Folder | Purpose |
|--------|---------|
| `_raw/` | Raw, unprocessed input data (read-only) |
| `_knowledge/` | Processed knowledge base content |
| `_assets/` | Generated outputs like demos, HTML files, reports |

Folders prefixed with `_` are system folders for metadata and process organization rather than actual knowledge content.

## Conventions

### Linking

Use Obsidian-style links (`[[Page Name]]`) to reference detailed explanations and connect related concepts.

### Terminology

Maintain a Dictionary to track and define terms used throughout the knowledge base.

### Formatting

- Prefer text sections with headings over tables for better link referencing
- Use tables sparingly and only when necessary
- Avoid links inside tables to minimize syntax collisions

### Diagrams

Use [D2](https://d2lang.com/) declarative diagramming language for infographics and UML diagrams.

## Getting Started

1. Clone this repository
2. Open the folder in Obsidian
3. Start exploring or contributing to the knowledge base

## Contributing

When brainstorming with an AI agent:
- Changes are considered drafts until explicitly committed
- Review and approve changes before finalizing
- Keep the `_raw/` and `_assets/` folders outside of git repository: git is not designed to store large files
