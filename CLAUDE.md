# CLAUDE.md

## Plugin Overview

HTML generation and editing plugins for GUIChat. Meta package combining HTML generation and editing.

## Common Guidelines

For standard plugin development guidelines, see:
https://github.com/receptron/GUIChatPluginTemplate/blob/main/CLAUDE.md

## Plugin-Specific Notes

### Features
- Combined HTML generation and editing
- Unified interface for HTML workflows

### Related Plugins
- `@gui-chat-plugin/generate-html`: HTML generation
- `@gui-chat-plugin/edit-html`: HTML editing

### Page Isolation
- The page runs in an iframe without `allow-same-origin`, so its scripts cannot reach the host application. `localStorage` and cookies are not available to the page

### Dependencies
- `gui-chat-protocol`: Core protocol for GUI Chat plugins

## Updating This Document

When making spec changes through discussion with Claude, update this file to reflect new constraints or architectural decisions.
