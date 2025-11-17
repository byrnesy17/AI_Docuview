# CLAUDE.md - AI Assistant Guide for AI_Docuview

## Project Overview

**AI_Docuview** (branded as "MeetSearch Pro") is a Gradio-based web application designed for searching and analyzing document content, specifically meeting minutes. The application allows users to upload PDF and DOCX files, search through their contents, and view analytics about the documents.

**Deployment Target:** HuggingFace Spaces
**Framework:** Gradio 5.46.1
**Primary Language:** Python 3.x
**Application Entry Point:** `app.py`

---

## Repository Structure

```
AI_Docuview/
├── app.py                 # Main Gradio application
├── requirements.txt       # Python dependencies
├── setup.py              # spaCy model installation script (currently unused in main app)
├── index.html            # Minimal placeholder (not used by Gradio app)
├── apt.txt               # System dependencies (currently empty)
├── README.md             # HuggingFace Spaces configuration
├── .gitattributes        # Git LFS configuration for large files
└── CLAUDE.md             # This file
```

---

## Application Architecture

### Core Components

#### 1. DocumentSearch Class (`app.py:14-81`)

The main business logic class that handles:
- **Document Processing**: Extracts text from PDF and DOCX files
- **Search Functionality**: Case-insensitive keyword search across documents
- **Analytics**: Word counts, sentence counts, and statistics

**Key Methods:**
- `extract_text(file)` - Extracts text from PDF (PyPDF2) or DOCX (python-docx)
- `process_files(files)` - Processes multiple uploaded files and stores metadata
- `search_documents(query)` - Searches documents with simple keyword matching
- `get_stats()` - Returns aggregate statistics for all loaded documents

**State Management:**
- `self.documents`: List of extracted text content
- `self.metadata`: List of dictionaries containing filename, word_count, sentence_count, content

#### 2. Gradio Interface (`app.py:87-121`)

Three-tab interface:
- **Upload Tab**: File upload and processing
- **Search Tab**: Keyword search with highlighted results
- **Analytics Tab**: Document statistics display

---

## Key Technologies & Dependencies

### Python Packages (`requirements.txt`)
```
gradio>=4.0.0           # Web UI framework
python-docx>=0.8.11     # DOCX file parsing
pypdf2>=3.0.1           # PDF file parsing
```

### Currently Unused Dependencies
- `setup.py` references spaCy but it's not used in the main application
- Consider removing if not planned for future features

---

## Development Workflows

### Local Development Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application locally
python app.py
```

The app will launch with `share=True`, creating a public Gradio link.

### HuggingFace Spaces Deployment

The `README.md` file serves as the HuggingFace Spaces configuration:
- SDK: Gradio 5.46.1
- Entry point: `app.py`
- Auto-deploys on push to main branch

### Git Workflow

- Uses Git LFS for large binary files (models, archives, etc.)
- Feature branches should follow pattern: `claude/claude-md-*`
- Current development branch: `claude/claude-md-mi2e507kgrcram1i-01UsPK6fdBjVdSisEtGADg9v`

---

## Code Conventions & Patterns

### Error Handling
- Try-except blocks for file operations
- Import errors are caught but only print warnings
- Processing errors return error strings rather than raising exceptions

### Text Processing
- Uses regex for word counting: `re.findall(r'\w+', text)`
- Sentence splitting: `re.split(r'[.!?]+', text)`
- Case-insensitive search via `.lower()`

### UI/UX Patterns
- Emoji indicators (✅, 📄, 🔍) for visual feedback
- Results truncated to 500 characters with "..."
- Simple markdown highlighting: `**{query}**`

### Code Style
- Docstrings for all methods
- Clear variable naming
- Gradio Blocks API for layout
- `gr.themes.Soft()` theme applied

---

## Testing & Quality Assurance

### Manual Testing Checklist
1. Upload single PDF file
2. Upload single DOCX file
3. Upload multiple mixed files
4. Search for existing keywords
5. Search for non-existent keywords
6. View statistics without files
7. View statistics with files

### Known Limitations
- No persistence: Documents cleared on page refresh
- Simple substring search (no fuzzy matching, stemming, or NLP)
- Results limited to first 500 characters
- No pagination for large result sets
- Highlighting is case-sensitive in results display

---

## Common AI Assistant Tasks

### Adding New File Format Support
1. Add dependency to `requirements.txt`
2. Extend `extract_text()` method in `DocumentSearch` class
3. Add file extension to `file_types` in Upload tab
4. Test with sample files

### Enhancing Search Functionality
- Current search location: `app.py:53-70`
- Consider: regex search, proximity search, phrase matching
- Modify `search_documents()` method
- Update UI to support advanced query syntax if needed

### Adding New Analytics
1. Calculate metric in `process_files()` and store in metadata
2. Create new method in `DocumentSearch` class
3. Add UI component in Analytics tab
4. Connect with `click()` event

### UI Improvements
- Modify theme: Change `gr.themes.Soft()` to other built-in themes
- Add components between `app.py:87-121`
- Use Gradio components: `gr.Textbox`, `gr.Button`, `gr.Markdown`, etc.

---

## Security Considerations

### Input Validation
- File type restrictions enforced by Gradio: `[".pdf", ".docx"]`
- No file size limits currently enforced
- No sanitization of extracted text (potential XSS if rendering as HTML)

### Recommendations for AI Assistants
- Always validate file uploads before processing
- Sanitize text before displaying in results
- Consider adding file size limits
- Implement rate limiting for production use
- Be cautious with user-provided regex patterns

---

## Performance Considerations

### Current Bottlenecks
- All documents stored in memory (`self.documents`, `self.metadata`)
- No streaming for large files
- Full text search is O(n) for each query
- No indexing or caching

### Optimization Opportunities
- Implement text indexing (consider `whoosh` or `elasticsearch`)
- Add caching for frequently accessed files
- Paginate results for large document sets
- Use generators for file processing
- Consider async processing for multiple files

---

## Future Enhancement Ideas

### Short-term
- Add file size validation
- Implement result pagination
- Add export functionality (CSV, JSON)
- Improve search highlighting (case-insensitive)
- Add date filtering

### Medium-term
- Integrate NLP for semantic search
- Add document categorization
- Implement user sessions
- Add database persistence (SQLite)
- Multi-language support

### Long-term
- AI-powered summarization
- Entity extraction (people, dates, topics)
- Graph visualization of document relationships
- Real-time collaboration features
- API endpoints for programmatic access

---

## Debugging Guide

### Common Issues

**Import Errors:**
```python
Missing dependencies
```
- Solution: Install missing packages from `requirements.txt`

**Empty Results:**
- Check if files were processed successfully
- Verify query matches document content (case-insensitive)
- Ensure files contain extractable text (not scanned images)

**PDF Extraction Issues:**
- Some PDFs are scanned images without OCR text
- PyPDF2 may fail on encrypted PDFs
- Solution: Add OCR support (pytesseract) for image-based PDFs

### Logging
Currently minimal logging. To add:
```python
import logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
```

---

## HuggingFace Spaces Specific

### Configuration (`README.md`)
- Title: "AI Docuview"
- Emoji: 🌖
- Color scheme: purple to blue gradient
- SDK version must match `requirements.txt`

### Deployment Notes
- Gradio `share=True` creates public tunnel
- No authentication currently implemented
- Files are temporary and not persisted
- Consider adding HF authentication for private use

---

## Git LFS Configuration

`.gitattributes` is configured for machine learning files:
- Model files: `.pkl`, `.pt`, `.h5`, `.onnx`, etc.
- Archives: `.zip`, `.tar`, `.gz`, etc.
- Currently no large files in repository

---

## Quick Reference Commands

```bash
# Run application
python app.py

# Install dependencies
pip install -r requirements.txt

# Check Python version
python --version

# Test imports
python -c "import gradio; import docx; import PyPDF2; print('OK')"

# Create feature branch
git checkout -b claude/your-feature-name

# Commit changes
git add .
git commit -m "Description of changes"

# Push to remote
git push -u origin claude/your-feature-name
```

---

## Contact & Resources

- **HuggingFace Spaces Docs**: https://huggingface.co/docs/hub/spaces-config-reference
- **Gradio Documentation**: https://www.gradio.app/docs
- **PyPDF2 Docs**: https://pypdf2.readthedocs.io/
- **python-docx Docs**: https://python-docx.readthedocs.io/

---

## Version History

- **Initial Version**: Basic document upload and search functionality
- **Current State**: Single-file application with three-tab interface

---

## Notes for AI Assistants

### When Making Changes:
1. Always read the file before editing
2. Test changes locally before committing
3. Update this CLAUDE.md if architecture changes
4. Follow existing code patterns and conventions
5. Add docstrings for new methods
6. Consider backward compatibility

### Best Practices:
- Keep the single-file structure unless complexity demands otherwise
- Prioritize user experience and simplicity
- Document any new dependencies
- Test with both PDF and DOCX files
- Consider edge cases (empty files, large files, corrupted files)

### Code Quality:
- Run the application after changes to verify functionality
- Check for proper error handling
- Ensure UI remains responsive
- Validate that Gradio components are properly connected
- Test with different file sizes and types

---

**Last Updated**: 2025-11-17
**Document Version**: 1.0.0
