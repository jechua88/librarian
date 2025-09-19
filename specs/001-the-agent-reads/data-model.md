# Data Model: File Organization Agent

## Core Entities

### FileRecord
Represents a file being analyzed or organized.

**Fields**:
- `id`: Unique identifier (UUID)
- `original_path`: Absolute path to original file location
- `current_path`: Current file location (may differ after moves)
- `filename`: Original filename
- `extension`: File extension (normalized, lowercase)
- `size_bytes`: File size in bytes
- `created_at`: File creation timestamp
- `modified_at`: File last modification timestamp
- `content_hash`: SHA256 hash of file content
- `metadata_hash`: Hash of extracted metadata for change detection
- `is_duplicate`: Boolean indicating if file is identified as duplicate
- `duplicate_group_id`: Links files that are duplicates of each other

**Relationships**:
- One-to-one with FileAnalysis
- One-to-many with FileOperations (history of moves/renames)
- Many-to-one with OrganizationSession

### FileAnalysis
Contains extracted content and classification results.

**Fields**:
- `file_record_id`: Foreign key to FileRecord
- `extracted_text`: Text content extracted from file
- `metadata_json`: JSON blob of file metadata (EXIF, document properties, etc.)
- `classification_result`: Predicted category/folder
- `confidence_score`: Classification confidence (0.0-1.0)
- `classification_method`: Method used (rule_based, ml_classifier, hybrid)
- `features_vector`: Serialized feature vector for ML classification
- `manual_classification`: User-provided classification override
- `analysis_timestamp`: When analysis was performed
- `analyzer_version`: Version of analyzer that processed this file

**Validation Rules**:
- `confidence_score` must be between 0.0 and 1.0
- `classification_method` must be one of: rule_based, ml_classifier, hybrid, manual
- `extracted_text` limited to 1MB to prevent excessive storage

**State Transitions**:
- New → Analyzed → (Optional) Manually_Reviewed → Classified

### OrganizationPlan
Represents a complete organization proposal for a set of files.

**Fields**:
- `id`: Unique identifier (UUID)
- `session_id`: Foreign key to OrganizationSession
- `source_directory`: Root directory being organized
- `target_structure`: JSON representation of proposed folder structure
- `total_files`: Number of files in plan
- `estimated_moves`: Number of files that will be moved
- `estimated_renames`: Number of files that will be renamed
- `estimated_duplicates`: Number of duplicate files found
- `confidence_distribution`: JSON with confidence score distribution
- `review_queue_count`: Number of files requiring manual review
- `created_at`: Plan creation timestamp
- `status`: Plan status (draft, approved, executed, failed, rolled_back)

**Validation Rules**:
- `status` must be one of: draft, approved, executed, failed, rolled_back
- Cannot execute plan with status other than 'approved'
- `review_queue_count` must match actual count of low-confidence files

### PlannedOperation
Individual file operation within an organization plan.

**Fields**:
- `id`: Unique identifier (UUID)
- `plan_id`: Foreign key to OrganizationPlan
- `file_record_id`: Foreign key to FileRecord
- `operation_type`: Type of operation (move, rename, create_folder, quarantine)
- `source_path`: Current file location
- `target_path`: Proposed new location
- `new_filename`: Proposed new filename (if renaming)
- `requires_review`: Boolean indicating if manual review required
- `execution_order`: Order in which operation should be executed
- `rollback_info`: JSON with information needed for rollback

**Validation Rules**:
- `operation_type` must be one of: move, rename, create_folder, quarantine
- `target_path` must be within scope boundaries
- `source_path` must exist when plan is approved
- Cannot have circular dependencies in execution_order

### OrganizationSession
Tracks a complete organization workflow from analysis to execution.

**Fields**:
- `id`: Unique identifier (UUID)
- `session_name`: User-friendly name for the session
- `source_directory`: Directory being organized
- `start_time`: Session start timestamp
- `end_time`: Session completion timestamp (null if ongoing)
- `status`: Session status (analyzing, planning, reviewing, executing, completed, failed)
- `configuration`: JSON blob with session-specific settings
- `stats`: JSON with session statistics (files processed, errors, etc.)
- `user_notes`: Free-text notes from user

**State Transitions**:
- New → Analyzing → Planning → Reviewing → Executing → Completed
- Any state can transition to Failed
- Completed sessions can be reopened for additional operations

### AuditLog
Immutable log of all file operations performed.

**Fields**:
- `id`: Unique identifier (UUID)
- `session_id`: Foreign key to OrganizationSession
- `operation_id`: Foreign key to PlannedOperation (if applicable)
- `timestamp`: When operation was performed
- `operation_type`: What type of operation (move, rename, create_folder, etc.)
- `source_path`: Original file/folder location
- `target_path`: New file/folder location
- `success`: Boolean indicating if operation succeeded
- `error_message`: Error details if operation failed
- `checksum_before`: File checksum before operation
- `checksum_after`: File checksum after operation
- `rollback_available`: Boolean indicating if operation can be rolled back

**Validation Rules**:
- Records are immutable once created
- `checksum_before` and `checksum_after` must match for successful moves
- Failed operations must have `error_message`

### ReviewQueue
Files requiring manual classification decisions.

**Fields**:
- `id`: Unique identifier (UUID)
- `file_record_id`: Foreign key to FileRecord
- `session_id`: Foreign key to OrganizationSession
- `reason`: Why file requires review (low_confidence, conflicting_rules, etc.)
- `suggested_classification`: AI/rule-based suggestion
- `confidence_score`: Confidence in suggestion
- `alternative_suggestions`: JSON array of alternative classifications
- `user_decision`: User's final classification choice
- `reviewed_at`: Timestamp of user review
- `reviewer_notes`: Optional notes from reviewer

**State Transitions**:
- Pending → Under_Review → Resolved
- Can return to Pending if user requests re-analysis

### DuplicateGroup
Groups files that are duplicates of each other.

**Fields**:
- `id`: Unique identifier (UUID)
- `content_hash`: SHA256 hash shared by all files in group
- `file_count`: Number of files in duplicate group
- `total_size`: Combined size of all duplicates
- `primary_file_id`: Foreign key to FileRecord for the "canonical" file
- `resolution_strategy`: How duplicates should be handled (keep_all, keep_primary, etc.)
- `resolved`: Boolean indicating if duplicates have been handled
- `resolved_at`: Timestamp of resolution

**Validation Rules**:
- All files in group must share the same `content_hash`
- `primary_file_id` must reference a file in the group
- Cannot resolve group without specifying strategy

## Database Schema Considerations

### Indexes
- `FileRecord.content_hash` - for duplicate detection
- `FileRecord.original_path` - for path lookups
- `FileAnalysis.confidence_score` - for review queue queries
- `AuditLog.timestamp` - for chronological queries
- `AuditLog.session_id` - for session-specific logs

### Constraints
- Foreign key constraints between all related entities
- Check constraints for enum-like fields (status, operation_type, etc.)
- Unique constraints on paths within sessions
- NOT NULL constraints on critical fields

### Transaction Boundaries
- File analysis operations within single transaction
- Plan creation as atomic operation
- Plan execution with rollback points every N operations
- Audit logging in separate transactions to ensure persistence

## Storage Estimates
- FileRecord: ~200 bytes per file
- FileAnalysis: ~1KB per file (with extracted text)
- AuditLog: ~100 bytes per operation
- For 10,000 files: ~12MB total storage
- SQLite can handle millions of records efficiently