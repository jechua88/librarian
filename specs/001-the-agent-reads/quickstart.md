# Quickstart Guide: File Organization Agent

## Prerequisites
- Python 3.11 or higher
- 500MB+ available disk space for database and logs
- Read/write access to directories you want to organize

## Installation

### Option 1: Using pip (recommended)
```bash
pip install librarian-organizer
```

### Option 2: From source
```bash
git clone https://github.com/librarian/file-organizer.git
cd file-organizer
pip install -e .
```

### Option 3: Standalone executable
Download the appropriate executable for your platform from the releases page.

## Quick Start

### 1. Basic Organization (CLI)
Organize a folder with default settings:

```bash
# Scan and analyze files (dry run)
librarian scan ~/Downloads --dry-run

# Review the proposed organization
librarian preview

# Execute the organization
librarian apply --confirm
```

### 2. Step-by-Step Workflow

#### Step 1: Initialize session
```bash
librarian init ~/Downloads --name "Downloads Cleanup"
```

#### Step 2: Scan files
```bash
librarian scan --recursive --exclude "*.tmp" ".*"
```
*Output: Found 1,247 files (2.3 GB) in 15 seconds*

#### Step 3: Analyze content
```bash
librarian analyze --enable-ml --confidence-threshold 0.85
```
*Output: Classified 1,180 files, 67 need review*

#### Step 4: Review uncertain classifications
```bash
librarian review
```
*Interactive review interface opens*

#### Step 5: Generate organization plan
```bash
librarian plan --strategy hybrid --naming standardize
```
*Output: Plan created - 1,247 operations (895 moves, 234 renames, 12 folders)*

#### Step 6: Preview changes
```bash
librarian preview --show-tree
```

#### Step 7: Execute (dry run first)
```bash
# Dry run to see what would happen
librarian execute --dry-run

# Actually perform the organization
librarian execute --confirm
```

#### Step 8: Verify results
```bash
librarian status
librarian log --recent
```

### 3. Using the Web Interface

#### Start the web server
```bash
librarian web --port 8080 --open
```

#### Access the interface
Open http://localhost:8080 in your browser and follow the guided workflow.

## Common Scenarios

### Organizing Downloads Folder
```bash
# Conservative approach with manual review
librarian init ~/Downloads --name "Downloads Organization"
librarian scan --exclude "*.part" "*.crdownload"
librarian analyze --confidence-threshold 0.9
librarian review --batch-size 10
librarian execute --create-backup
```

### Organizing Photo Collection
```bash
# Focus on date-based organization
librarian init ~/Pictures --name "Photo Organization"
librarian scan --include "*.jpg" "*.png" "*.heic" "*.raw"
librarian analyze --strategy by_date
librarian plan --naming date_prefix
librarian execute --dry-run
```

### Deduplication Focus
```bash
# Find and handle duplicates across multiple folders
librarian init ~/Documents ~/Downloads ~/Desktop --name "Deduplication"
librarian scan --find-duplicates
librarian duplicates --interactive
librarian execute --confirm
```

### Large Archive Organization
```bash
# Handle large collections with progress tracking
librarian init /media/archive --name "Archive Organization"
librarian scan --batch-size 1000
librarian analyze --parallel 4
librarian plan --strategy by_content
librarian execute --resume-on-failure
```

## Configuration

### Basic Configuration File
Create `~/.librarian/config.yaml`:

```yaml
default_settings:
  confidence_threshold: 0.85
  naming_convention: standardize
  folder_strategy: hybrid
  create_backup: true
  parallel_workers: 4

file_patterns:
  documents: ["*.pdf", "*.docx", "*.txt", "*.md"]
  images: ["*.jpg", "*.png", "*.gif", "*.svg"]
  videos: ["*.mp4", "*.avi", "*.mkv", "*.mov"]
  archives: ["*.zip", "*.tar.gz", "*.rar", "*.7z"]

exclude_patterns:
  - ".*"           # Hidden files
  - "thumbs.db"    # Windows thumbnails
  - "*.tmp"        # Temporary files
  - "node_modules" # Development folders

classification_rules:
  - pattern: "invoice_*.pdf"
    category: "Finance/Invoices"
    confidence: 1.0
  - pattern: "IMG_[0-9]+.*"
    category: "Photos/Camera"
    confidence: 0.9
```

### Environment Variables
```bash
# Database location
export LIBRARIAN_DB_PATH="/path/to/librarian.db"

# Log level
export LIBRARIAN_LOG_LEVEL="INFO"

# OpenAI API key for enhanced classification
export OPENAI_API_KEY="your-api-key"

# Web interface settings
export LIBRARIAN_WEB_HOST="0.0.0.0"
export LIBRARIAN_WEB_PORT="8080"
```

## Troubleshooting

### Common Issues

#### Permission Errors
```bash
# Check directory permissions
librarian check-permissions ~/target-directory

# Run with elevated privileges (if necessary)
sudo librarian execute --confirm
```

#### Large File Handling
```bash
# Process large files separately
librarian scan --min-size 100MB --max-files 50
librarian analyze --streaming
```

#### Memory Issues
```bash
# Reduce memory usage
librarian analyze --batch-size 100 --low-memory
```

#### Recovery from Interruption
```bash
# Resume interrupted session
librarian resume --session-id abc123

# Check for incomplete operations
librarian status --show-incomplete
```

### Getting Help
```bash
# Built-in help
librarian --help
librarian scan --help

# Verbose output for debugging
librarian scan --verbose --log-file debug.log

# Check system compatibility
librarian doctor
```

## Best Practices

### Before Running
1. **Backup Important Data**: Always backup before organizing important files
2. **Start Small**: Test with a small folder first
3. **Review Settings**: Check configuration matches your preferences
4. **Check Disk Space**: Ensure adequate space for operations and logs

### During Organization
1. **Monitor Progress**: Use `librarian status` to track progress
2. **Review Suggestions**: Don't auto-accept all AI suggestions
3. **Handle Duplicates Carefully**: Review duplicate decisions manually
4. **Watch for Errors**: Monitor logs for permission or space issues

### After Organization
1. **Verify Results**: Check that files are where expected
2. **Test Access**: Ensure applications can still find moved files
3. **Update Bookmarks**: Update any saved file paths
4. **Clean Up**: Archive old logs and temporary files

## Integration Examples

### Shell Scripts
```bash
#!/bin/bash
# Daily download folder cleanup
librarian init ~/Downloads --name "Daily Cleanup $(date +%Y-%m-%d)"
librarian scan --modified-within 1d
librarian analyze --auto-execute --confidence-threshold 0.95
librarian clean --remove-empty-folders
```

### Cron Jobs
```bash
# Weekly photo organization
0 2 * * 0 /usr/local/bin/librarian auto-organize ~/Pictures --strategy by_date

# Monthly duplicate cleanup
0 3 1 * * /usr/local/bin/librarian find-duplicates ~/Documents --auto-resolve
```

### API Integration
```python
import requests

# Start organization via API
response = requests.post('http://localhost:8080/api/sessions', json={
    'name': 'API Organization',
    'directory': '/path/to/organize',
    'settings': {
        'confidence_threshold': 0.9,
        'enable_ml_classification': True
    }
})

session_id = response.json()['session_id']
print(f"Started session: {session_id}")
```

## Next Steps

- Read the full documentation at [docs.librarian.org](https://docs.librarian.org)
- Join the community at [github.com/librarian/file-organizer/discussions](https://github.com/librarian/file-organizer/discussions)
- Report issues at [github.com/librarian/file-organizer/issues](https://github.com/librarian/file-organizer/issues)
- Contribute to development at [github.com/librarian/file-organizer](https://github.com/librarian/file-organizer)

## Support

For support questions:
- Check the FAQ in the documentation
- Search existing GitHub issues
- Ask in GitHub Discussions
- Email support@librarian.org for commercial support