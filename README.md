# XYZ Workspace

Local-first macOS desktop workbench for on-device MLX multimodal inference, document research, and local image generation on Apple silicon.

## Overview

XYZ keeps conversations, reference attachments, incremental knowledge indices, long-form writing drafts, and image generation queues inside a single native workspace with explicit network boundaries and recoverable local storage.

## Capabilities

- Local multimodal chat supporting images, PDF, Word, plain text, and Markdown attachments with four reasoning levels (`off`, `low`, `medium`, `xhigh`).
- `XYZ Image` local generation queue with prompt and negative-prompt controls, aspect and quality presets, reference images, and pause, resume, cancel, and retry state.
- Persistent project spaces, incremental knowledge indexing, source-grounded reading, versioned drafts, and Markdown, Word, and PDF export.
- Explicit local-only vs. web-search network toggle so safe mode performs zero outbound requests and online search sends only the active query or URL.
- Local file actions (open, reveal, create, move to Trash) show exact target paths and wait for explicit confirmation.

## Key engineering decisions

Text inference and image generation run on separate lifecycles so idle engines unload cleanly, limiting Metal unified-memory contention while keeping active engines warm across queued jobs.

Drafts, project state, and pending image queues persist locally across restarts, with preview states isolated from active workspaces.

## Interface

![XYZ local image generation queue](assets/image-queue-preview.png)

## Stack

Swift, SwiftUI, MLX, Metal, targeting macOS 14+ on Apple silicon.

## Documentation

- [Architecture overview](docs/architecture.md)
- [Verification notes](docs/validation.md)

Application source and local model weights remain private.
