# 📖 Complete Usage Guide

## Table of Contents
1. [Getting Started](#getting-started)
2. [Creating Projects](#creating-projects)
3. [Uploading Documents](#uploading-documents)
4. [Querying Documents](#querying-documents)
5. [Managing Projects](#managing-projects)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for AI features)
- Optional: Claude API key for production use

### Installation
No installation required! Simply:
1. Download or clone the repository
2. Open `frontend/index.html` in your browser
3. Start using immediately

---

## Creating Projects

### Step 1: Click "New Project"
![New Project Button](../screenshots/new-project.png)

Find the "➕ New Project" button in the projects sidebar.

### Step 2: Enter Project Details
- **Name** (Required): Give your project a descriptive name
  - Examples: "Q4 Marketing Analysis", "Legal Case #2024-01", "PhD Research"
- **Description** (Optional): Add context about the project
  - Examples: "Client deliverables for Q4 review", "Contract dispute documentation"

### Step 3: Click "Create Project"
Your project appears in the sidebar and is automatically selected.

---

## Uploading Documents

### Method 1: Drag & Drop
1. Select a project from the sidebar
2. Drag files from your computer
3. Drop them onto the upload area
4. Files process automatically

### Method 2: Click to Browse
1. Select a project
2. Click the upload area
3. Select one or multiple files
4. Click "Open"

### Supported File Types
- **PDF** (.pdf) - Reports, papers, scanned documents
- **Word** (.doc, .docx) - Contracts, drafts, letters
- **Excel** (.xls, .xlsx) - Data, spreadsheets, analysis
- **PowerPoint** (.pptx) - Presentations, slide decks
- **Text** (.txt) - Notes, transcripts, plain text

### What Happens During Upload?
1. **File validation** - Checks format and size
2. **Processing** - Extracts text content
3. **Word count** - Calculates document statistics
4. **Storage** - Adds to project file list
5. **Ready** - File available for queries

### File Display
Each uploaded file shows:
- 📕 **Icon** - Visual indicator of file type
- **Filename** - Original file name
- **Word count** - Total words extracted
- **File size** - Size in MB
- **Upload time** - When it was added
- **Delete button** - Remove if needed

---

## Querying Documents

### How It Works
The AI analyzes ALL documents in your selected project to answer your questions.

### Step 1: Select a Project
Make sure you have a project selected with uploaded documents.

### Step 2: Enter Your Question
Type naturally, as if asking a colleague:
- ❌ Bad: "find contract payment"
- ✅ Good: "What are the payment terms in the contract?"

### Step 3: Click "Get Answer"
The AI will:
1. Search through all project documents
2. Find relevant sections
3. Generate a comprehensive answer
4. Cite which files were referenced

### Question Types That Work Best

#### Summarization
- "Summarize all documents in this project"
- "What are the main points across these files?"
- "Give me an overview of the key information"

#### Extraction
- "What are the deadlines mentioned?"
- "List all action items"
- "Extract contact information"
- "Find budget numbers"

#### Comparison
- "Compare the approaches in document A vs B"
- "What themes appear across all files?"
- "How do the recommendations differ?"

#### Analysis
- "What are the risks identified?"
- "What conclusions can be drawn?"
- "What patterns emerge from the data?"

#### Specific Queries
- "When is the project deadline?"
- "Who is responsible for marketing?"
- "What's the total budget?"

### Quick Question Shortcuts
Click pre-made questions for common use cases:
- **Summarize All** - Get overview of entire project
- **Key Findings** - Extract main insights
- **Compare Themes** - Find common threads
- **Action Items** - List tasks and todos

### Understanding Answers

Answers include:
- **Main response** - AI-generated answer
- **File count** - How many files were analyzed
- **Response time** - How fast the answer was generated

The AI will cite specific files when possible, helping you verify information.

---

## Managing Projects

### Viewing Projects
All projects appear in the sidebar with:
- Project name
- Number of files (badge)
- Creation date
- Active highlight (current project)

### Renaming Projects
1. Find the project in sidebar
2. Click "✏️ Rename" button
3. Enter new name
4. Confirm

### Deleting Projects
1. Find the project in sidebar
2. Click "🗑️ Delete" button
3. Confirm deletion (this deletes all files!)
4. Project removed permanently

### Switching Projects
Simply click any project in the sidebar to:
- View its files
- Upload new documents
- Query its contents

---

## Best Practices

### Organizing Projects

**Do:**
- ✅ Create separate projects for different topics
- ✅ Use descriptive project names
- ✅ Group related documents together
- ✅ Add project descriptions for context

**Don't:**
- ❌ Mix unrelated documents in one project
- ❌ Use vague names like "Project 1"
- ❌ Upload duplicates

### Naming Conventions

**Projects:**
- Format: "[Type] - [Topic] - [Date/Version]"
- Examples:
  - "Research - Climate Change - 2025"
  - "Client - Acme Corp - Q1 Review"
  - "Legal - Contract Analysis - v2"

**Files:**
- Keep original descriptive names
- Use consistent naming if uploading related files

### Optimizing Queries

**Be Specific:**
- ❌ "What does it say?"
- ✅ "What are the payment terms in section 3?"

**Provide Context:**
- ❌ "Summary"
- ✅ "Summarize the methodology sections across all research papers"

**Ask Follow-ups:**
- First: "What are the main findings?"
- Then: "Expand on the third finding"

### File Management

**Upload Strategy:**
- Upload all related files at once
- Organize by topic, not by file type
- Remove outdated versions

**File Limits:**
- Keep files under 10MB for best performance
- Break large PDFs into sections if needed

---

## Troubleshooting

### No Response to Questions

**Issue:** Clicking "Get Answer" does nothing

**Solutions:**
1. Check project has uploaded files
2. Verify internet connection
3. Check browser console for errors
4. Try refreshing the page

### File Upload Failed

**Issue:** File won't upload

**Solutions:**
1. Check file format is supported
2. Verify file isn't corrupted
3. Try a smaller file first
4. Check file isn't password-protected

### Slow AI Responses

**Issue:** Answers take too long

**Solutions:**
1. Normal range is 2-5 seconds
2. Large projects may take longer
3. Check internet speed
4. Try with fewer files first

### Project Won't Delete

**Issue:** Delete button doesn't work

**Solutions:**
1. Make sure you confirmed the deletion
2. Try refreshing the page
3. Check no files are being processed

### Files Not Showing

**Issue:** Uploaded files don't appear

**Solutions:**
1. Verify correct project is selected
2. Wait for processing to complete
3. Check file format is supported
4. Refresh the page

### API Errors

**Issue:** "Unable to generate answer" message

**Solutions:**
1. Check internet connection
2. Verify Claude API is accessible
3. Try again in a few moments
4. Check browser console for specific errors

---

## Advanced Tips

### Power User Techniques

1. **Multi-stage Queries**
   - First: Get overview
   - Then: Deep dive on specific topics
   - Finally: Compare findings

2. **Project Templates**
   - Create standard projects for recurring tasks
   - Use consistent file organization
   - Save common questions

3. **Batch Processing**
   - Upload all files at once
   - Run multiple queries in sequence
   - Export/save important answers

### Keyboard Shortcuts

- **Enter** in query field: Submit question
- **Escape**: Close modals
- **Click project name**: Quick switch

---

## Common Use Cases

### Academic Research
1. Create project: "Literature Review - Topic"
2. Upload: Research papers (PDFs)
3. Query: "Compare methodologies", "What gaps exist?"

### Business Analysis
1. Create project: "Market Analysis - Q4"
2. Upload: Reports, spreadsheets, presentations
3. Query: "What are the trends?", "ROI analysis?"

### Legal Work
1. Create project: "Case - Client Name"
2. Upload: Contracts, correspondence, evidence
3. Query: "Find obligations", "What are the dates?"

### Content Creation
1. Create project: "Article - Topic"
2. Upload: Sources, notes, drafts
3. Query: "Key statistics", "Quote sources"

---

## FAQ

**Q: Is my data saved?**
A: No, data is stored in browser memory only. Refresh = data lost.

**Q: Can I export answers?**
A: Currently, copy/paste. Export feature planned.

**Q: How many files can I upload?**
A: No hard limit, but performance best with <20 files per project.

**Q: Does it work offline?**
A: File management yes, AI queries require internet.

**Q: Can multiple people use same projects?**
A: No, currently single-user. Collaboration coming soon.

**Q: Is it free?**
A: Demo is free. Production use requires Claude API key.

---

## Need More Help?

- 📧 Email: your.email@example.com
- 💬 GitHub Issues: [Link to issues]
- 📚 Documentation: [Link to docs]
- 🎥 Video Tutorial: [Link to video]

---

Happy documenting! 🚀
