---
title: "Product Requirements Document: Distillio"
author: hana
date: 2026-05-07
status: complete
releaseMode: phased
classification:
  projectType: web_app
  domain: edtech
  complexity: medium
  projectContext: greenfield
---

# Product Requirements Document — Distillio

**Author:** hana
**Date:** 2026-05-07

## Executive Summary

Distillio is a local-first video study assistant that transforms lecture recordings into readable lecture prose, structured study guides, quiz questions, and SM-2 spaced repetition flashcards — with zero cloud dependencies. All AI runs locally via Ollama.

The product targets self-study learners — students, professionals upskilling, and lifelong learners — who face a gap between passive video consumption and active learning. Existing solutions are cloud-dependent (Notebook LM), require API keys (StudyLens), or produce raw transcripts without synthesis.

Distillio bridges this gap with an integrated 6-stage pipeline: ingest → Whisper transcription → keyframe extraction with qwen2.5vl vision analysis (injecting transcript context for +26% quality improvement) → timestamp alignment → readable lecture prose generation → study guide production (summary, key concepts, quiz, flashcards). Keyframe images are embedded inline in the prose with explanatory captions. Output is available in Markdown and HTML.

Built across two repositories — `distillio-backend` (Django + DRF + Channels + Celery + Redis) and `distillio-frontend` (React SPA) — the architecture prioritizes API-first design, async task processing, and real-time WebSocket progress updates.

### What Makes This Special

Three factors no other tool combines: **fully local privacy** (zero data leaves the machine), **Notebook LM-grade output quality** (narrative prose with embedded frames, not transcript dumps), and **built-in spaced repetition** (SM-2 flashcards for long-term retention). The secret sauce is **Context-Aware Vision Alignment** — injecting Whisper transcript context into the vision model prompt improves frame description quality by +26% over naive analysis.

### Project Classification

- **Type:** Web Application (React SPA + Django REST API)
- **Domain:** EdTech (self-study learning tools)
- **Complexity:** Medium (low EdTech compliance surface for single-user local tool; high technical complexity from multi-stage AI pipeline)
- **Context:** Greenfield

## Success Criteria

### User Success

- SM-2 flashcard metrics show improved recall over 2+ weeks of review
- A 60-minute lecture produces a full study package in under 10 minutes processing time
- User chooses readable lecture prose over re-watching the video
- User consistently uses Distillio for new lectures instead of manual note-taking

### Technical Success

- Pipeline completes reliably for MP4/MKV files up to 2 hours
- All models (Whisper + qwen2.5vl + qwen2.5-coder) run within 32GB RAM on CPU without OOM
- Markdown and HTML export produce correctly formatted output

## Product Scope

### Phase 1 — MVP

**Strategy:** Problem-solving MVP. Core question: "Does Distillio save time and improve retention compared to manual note-taking?"

**Capabilities:**
- Video ingest (MP4/MKV) via web UI drag-and-drop
- Whisper transcription with embedded caption fallback
- Keyframe extraction + qwen2.5vl vision description with transcript context injection
- Timestamp alignment of frames with transcript
- Readable lecture prose with inline embedded keyframes and explanatory captions
- Study guide (summary, key concepts, quiz with answer keys)
- SM-2 spaced repetition flashcards with rating (Again/Hard/Good/Easy)
- Cross-course flashcard review
- Course organization (create, rename, merge, delete courses with isolated per-course data)
- Markdown and HTML export including all components
- WebSocket real-time progress per pipeline stage
- Two-repo architecture (Django backend + React frontend)

### Phase 2 — Growth

- Multi-source ingestion (PDFs, slides, YouTube URLs, podcasts)
- Conversational tutor with source-grounded citations
- Lecture series / course builder with cross-video knowledge graphs
- Obsidian / PKM auto-sync

### Phase 3 — Vision

- Audio overviews (local podcast-style TTS summaries)
- Plugin architecture (swappable Whisper variant, vision model, text model)
- PDF export

## User Journeys

### Journey 1: First Lecture — "From Video to Study Guide"

hana just finished a dense 45-minute technical lecture. She knows she'll forget the details within a week.

She opens Distillio and drags the MP4 into the upload area. The pipeline begins: Whisper transcribes the audio, keyframes are extracted, and qwen2.5vl describes each frame with context from what was being said. A progress bar with stage labels keeps her informed.

When processing completes, hana opens the "Readable Lecture" — clean narrative prose with embedded keyframe images and captions at relevant timestamps. It reads better than any raw transcript. She scrolls through "Key Concepts," confirms her understanding, then takes the auto-generated quiz. The quiz catches a misunderstanding she didn't realize she had.

She reviews the flashcards once and closes Distillio. The SM-2 scheduler surfaces these cards again at optimal intervals.

### Journey 2: Deep Review Mode

It's the end of the month. hana has processed 6 lectures across two courses.

She opens the flashcard review view. The spaced repetition algorithm prioritizes cards she's most likely to forget — some from 3 weeks ago, some from yesterday. She drills through 30 cards, marks several as "hard" for more frequent review.

After the session, she exports all 6 lectures' key concepts as a single Markdown file and drops it into her Obsidian vault. Her knowledge base now has structured, searchable notes from every lecture, linked by topic.

## Domain-Specific Requirements

### Privacy & Compliance

Local-first, single-user tool with no data collection, accounts, or student record storage. Personal self-study use falls outside FERPA/COPPA regulatory scope. Zero-data-leaves-machine architecture is inherent privacy compliance.

### Content Quality

AI-generated quiz and flashcard content must be factually accurate. User can review and regenerate individual output components (e.g., re-run quiz only) to correct inaccuracies.

### Course Organization

Each course is a separate project with its own folder structure in the UI, isolated data (transcripts, keyframes, study guides), and course-level CRUD operations.

## Innovation & Novel Patterns

### Detected Innovation Areas

1. **Context-Aware Vision Alignment** — Injecting Whisper transcript into the vision model prompt produces +26% better frame descriptions. Most video tools run frame analysis in isolation.
2. **Fully Local Notebook LM-Quality Pipeline** — No open-source tool combines Whisper + vision LLM + text LLM in an integrated local pipeline producing Notebook LM-grade outputs. Alternatives need API keys or produce only captions.
3. **Integrated Course + Spaced Repetition** — SM-2 flashcards and per-course memory are baked into the pipeline, making Distillio an end-to-end study system rather than a video processor with separate export.

### Validation Approach

- Verify each pipeline stage independently before integration
- Compare readable lecture quality against raw transcript
- Measure retention over 2 weeks of flashcard review

### Risk Mitigation

- Frame quality varies by lecture type — document best-fit content
- CPU-only performance is the bottleneck — aggressive frame sampling defaults with user-configurable quality/speed tradeoff

## Project-Type Requirements

### Technical Architecture

- **SPA:** React frontend communicates with Django REST API. Django serves built React static files in production
- **Real-Time:** Django Channels (ASGI) enables WebSocket progress updates
- **Async Tasks:** Celery + Redis for pipeline execution
- **AI Runtime:** Ollama as separate process (localhost:11434)
- **File Storage:** Local filesystem for videos and artifacts
- **Browser Support:** Modern Chrome, Firefox, Edge
- **SEO:** Not required — single-user local tool
- **Accessibility:** Basic WCAG — heading hierarchy, semantic HTML, readable contrast
- **Mobile:** Desktop-only for MVP

### Implementation Considerations

- CORS between React dev server and Django during development
- Django Channels requires Daphne or Uvicorn ASGI server
- Models unloaded between pipeline stages to manage memory within 32GB
- Pre-flight model availability check before pipeline starts

## Functional Requirements

### Video & Course Management

- FR1: User can upload MP4 and MKV video files via drag-and-drop
- FR2: User can create named course folders
- FR3: User can rename, merge, and delete courses
- FR4: User can view processed lecture history grouped by course
- FR5: User can search across lectures and study guides
- FR6: User can delete individual lectures and artifacts

### Transcription & Processing

- FR7: System transcribes audio using local Whisper
- FR8: System falls back to embedded captions if available
- FR9: System reports real-time progress per pipeline stage via WebSocket
- FR10: User can cancel processing mid-pipeline

### Vision Analysis

- FR11: System extracts keyframes using adaptive scene-change detection
- FR12: System describes each keyframe with transcript context injected into the prompt
- FR13: Frame descriptions are aligned with transcript timestamps

### Readable Lecture Generation

- FR14: System generates narrative prose from aligned transcript and frame descriptions
- FR15: Keyframe images are embedded inline at corresponding timestamps
- FR16: Each embedded frame includes a caption with its vision model description
- FR17: System explains each frame's relevance to surrounding lecture content

### Study Guide Generation

- FR18: System generates a per-lecture summary
- FR19: System extracts key concepts with explanations
- FR20: System generates quiz questions (MCQ and short-answer) with answer keys
- FR21: System generates SM-2 spaced repetition flashcards
- FR22: User can regenerate individual output components (e.g., re-run quiz only)

### Flashcard Review

- FR23: User reviews flashcards with SM-2 scheduling
- FR24: User rates cards (Again/Hard/Good/Easy) to influence intervals
- FR25: User reviews flashcards across all courses

### Export

- FR26: User exports study guides in Markdown format
- FR27: User exports study guides in HTML format
- FR28: Export includes all components (prose with frames, summary, concepts, quiz, flashcards)

## Non-Functional Requirements

### Performance

- A 60-minute lecture processes within 25 minutes on target hardware (i7-14700, 32GB RAM, CPU-only)
- WebSocket progress updates pushed at least every 5 seconds during pipeline execution
- Readable lecture and study guide views load within 2 seconds
- Flashcard review responds to input within 200ms

### Security

- Zero data egress — all processing is local
- File upload validation restricts to MP4/MKV with configurable max size
- Ollama API accessed over localhost only

### Integration

- Ollama API calls include timeout handling, retry logic, and graceful model-loading error messages
- System checks model availability before pipeline starts and reports missing models
