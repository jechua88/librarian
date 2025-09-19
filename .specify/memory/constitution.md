<!--
Sync Impact Report:
- Version change: NEW → 1.0.0
- Modified principles: NEW PROJECT - All principles newly defined
- Added sections: All sections (Core Principles, Safety Standards, Quality Gates, Governance)
- Removed sections: None (new constitution)
- Templates requiring updates:
  ✅ .specify/templates/plan-template.md (validated - Constitution Check section compatible)
  ✅ .specify/templates/spec-template.md (validated - no constitution-specific references)
  ✅ .specify/templates/tasks-template.md (validated - no constitution-specific references)
  ✅ .specify/templates/agent-file-template.md (validated - generic template)
  ✅ .claude/commands/*.md (validated - no agent-specific references found)
- Follow-up TODOs: None - all placeholders resolved
-->

# Librarian Constitution

## Core Principles

### I. Safety First
Operations MUST be reversible and logged. All file modifications require confirmation before execution.
No deletions are permitted - only moves to quarantine folders. Every action MUST be logged with
timestamps and be undoable via automated rollback scripts.

Rationale: File organization can cause data loss if not handled carefully. The safety-first approach
ensures users never lose data due to automated actions.

### II. Scope Containment
All operations MUST occur within the specified root folder path. No file access outside the designated
scope is permitted. Path traversal and symbolic link following outside scope boundaries are forbidden.

Rationale: Prevents accidental organization of system files or unrelated directories, ensuring the
tool operates only where intended.

### III. Dry-Run by Default
All operations MUST run in simulation mode by default, showing what would be changed without making
actual modifications. Real changes require explicit confirmation and the --execute flag.

Rationale: Allows users to preview and validate organizational changes before committing to them,
reducing the risk of unintended consequences.

### IV. Rule-Based Before AI
Deterministic rules (file extensions, naming patterns, metadata) MUST be applied before any AI-based
categorization. AI suggestions require confidence thresholds and human review via the Review queue.

Rationale: Ensures predictable behavior for common file types while using AI only for complex
organizational decisions that require human judgment.

### V. Content-Based Deduplication
Duplicate detection MUST use content hashes (SHA256) rather than filenames. Files with identical
content but different names are flagged as duplicates, with the decision to merge or keep separate
requiring user approval.

Rationale: Filename-based deduplication misses true duplicates and can incorrectly flag different
files as duplicates, while content hashing provides accurate duplicate detection.

## Safety Standards

File integrity verification through checksums before and after operations. Quarantine folder for
removed items with 30-day retention policy. Automated backup creation before bulk operations affecting
more than 10 files. All operations logged to `.librarian/logs/` with ISO timestamps.

## Quality Gates

Confidence scoring for AI suggestions with minimum 85% threshold for automatic actions. Manual review
queue for suggestions between 60-85% confidence. Below 60% confidence items are flagged for user
decision. Performance requirement: process 1000 files per minute on standard hardware.

## Governance

Constitution supersedes all implementation decisions. Any operation violating these principles MUST
be rejected with clear explanation. Updates to organizational rules require documentation in
`.librarian/rules/` directory. All changes MUST maintain backward compatibility with existing
log formats and rollback capabilities.

**Version**: 1.0.0 | **Ratified**: 2025-09-19 | **Last Amended**: 2025-09-19