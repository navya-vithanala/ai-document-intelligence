# Contributing to AI Document Intelligence

First off, thank you for considering contributing! 🎉

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

This project follows a simple code of conduct: Be kind and respectful. We're all here to learn and build cool stuff together.

## How Can I Contribute?

### 🐛 Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title** - Descriptive, specific
- **Steps to reproduce** - Numbered list
- **Expected behavior** - What should happen
- **Actual behavior** - What actually happens
- **Screenshots** - If applicable
- **Environment** - Browser, OS, etc.

Example:
```markdown
**Bug**: File upload fails for large PDFs

**Steps to reproduce:**
1. Create new project
2. Try to upload PDF larger than 5MB
3. See error message

**Expected:** File uploads successfully
**Actual:** Error: "Upload failed"
**Browser:** Chrome 120, macOS
**Screenshot:** [attached]
```

### 💡 Suggesting Features

Feature requests are welcome! Include:

- **Problem statement** - What problem does this solve?
- **Proposed solution** - How would it work?
- **Alternatives** - Other approaches considered?
- **Impact** - Who benefits?

Example:
```markdown
**Feature**: Export answers to PDF

**Problem:** Users want to save AI-generated answers

**Solution:** Add "Export PDF" button that generates formatted PDF with:
- Question asked
- AI answer
- Source files cited
- Timestamp

**Alternatives:** 
- Export to Markdown
- Copy to clipboard (already exists)

**Impact:** Helps researchers, students, professionals document findings
```

### 🔧 Code Contributions

Areas needing help:
- 🎨 UI/UX improvements
- 🐛 Bug fixes
- 📚 Documentation
- ✨ New features
- 🧪 Testing
- ♿ Accessibility

## Development Setup

### Prerequisites
- Web browser (Chrome recommended for development)
- Text editor (VS Code recommended)
- Git
- Basic HTML/CSS/JavaScript knowledge

### Getting Started

1. **Fork the repository**
```bash
# Click "Fork" button on GitHub
```

2. **Clone your fork**
```bash
git clone https://github.com/YOUR_USERNAME/ai-document-intelligence.git
cd ai-document-intelligence
```

3. **Create a branch**
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

4. **Make changes**
   - Edit `frontend/index.html`
   - Test in browser
   - Commit often with clear messages

5. **Test thoroughly**
   - Test in multiple browsers
   - Try different file types
   - Check responsive design
   - Verify no console errors

## Coding Standards

### HTML
```html
<!-- Use semantic HTML -->
<section class="projects-sidebar">
  <header class="card-header">
    <h2 class="card-title">Projects</h2>
  </header>
</section>

<!-- Not: -->
<div class="projects-sidebar">
  <div class="card-header">
    <div class="card-title">Projects</div>
  </div>
</div>
```

### CSS
```css
/* Use meaningful class names */
.project-item { }
.project-header { }
.project-name { }

/* Group related styles */
.project-item {
    /* Layout */
    display: flex;
    padding: 20px;
    
    /* Visual */
    background: white;
    border-radius: 16px;
    
    /* Animation */
    transition: all 0.3s ease;
}

/* Use CSS variables */
:root {
    --primary-color: #667eea;
    --text-color: #1a1a2e;
}
```

### JavaScript
```javascript
// Use clear function names
function createProject(name, description) {
    // Function body
}

// Add comments for complex logic
// Calculate word count by splitting on whitespace
const wordCount = content.split(/\s+/).length;

// Use const/let, not var
const projects = [];
let currentProjectId = null;

// Handle errors gracefully
try {
    await processFile(file);
} catch (error) {
    console.error('Error processing file:', error);
    showStatus('Failed to process file', 'error');
}
```

### File Organization
```
frontend/
├── index.html          # Main file (all-in-one for simplicity)
└── assets/            # For future: separate CSS/JS
    ├── css/
    ├── js/
    └── images/
```

## Pull Request Process

### Before Submitting

✅ **Checklist:**
- [ ] Code follows project standards
- [ ] Tested in Chrome, Firefox, Safari
- [ ] No console errors
- [ ] Responsive design works
- [ ] Comments added for complex code
- [ ] Documentation updated if needed
- [ ] Git commits are clear and atomic

### Commit Messages

Use clear, descriptive commit messages:

```bash
# Good ✅
git commit -m "Add drag-and-drop file upload functionality"
git commit -m "Fix: Project deletion not updating UI"
git commit -m "Improve: Reduce AI response time by 30%"

# Bad ❌
git commit -m "update"
git commit -m "fix bug"
git commit -m "changes"
```

Format:
```
<type>: <description>

[optional body]
[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting, CSS
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

### Creating Pull Request

1. **Push your branch**
```bash
git push origin feature/your-feature-name
```

2. **Open PR on GitHub**
   - Go to your fork
   - Click "New Pull Request"
   - Select your branch

3. **Fill out PR template**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement

## Testing
How was this tested?

## Screenshots
If applicable

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-reviewed
- [ ] Commented complex code
- [ ] Updated documentation
- [ ] No new warnings
- [ ] Tested on multiple browsers
```

4. **Respond to feedback**
   - Be open to suggestions
   - Make requested changes
   - Push updates to same branch

## Review Process

### What Reviewers Look For

**Code Quality:**
- Readable and maintainable
- Follows project conventions
- No code smells

**Functionality:**
- Works as intended
- No bugs introduced
- Edge cases handled

**Performance:**
- No unnecessary operations
- Efficient algorithms
- Smooth animations

**Design:**
- Consistent with existing UI
- Responsive
- Accessible

### Timeline

- Initial review: 1-3 days
- Feedback rounds: Ongoing
- Merge: When approved + CI passes

## Development Tips

### Testing Locally

```bash
# Option 1: Python server
python -m http.server 8000
# Visit: http://localhost:8000/frontend/

# Option 2: VS Code Live Server
# Install extension, right-click index.html, "Open with Live Server"
```

### Debugging

```javascript
// Add debug logs
console.log('Project created:', project);
console.log('Files uploaded:', files.length);

// Use browser DevTools
// Chrome: F12 or Cmd+Opt+I (Mac)
// Check Console, Network, Elements tabs
```

### Common Gotchas

1. **State Management**
   - Always update UI after state changes
   - Keep state and UI in sync

2. **File Handling**
   - Check file exists before accessing
   - Handle errors gracefully

3. **API Calls**
   - Add loading states
   - Handle network errors
   - Show user feedback

## Feature Development Guide

### Adding a New Feature

1. **Plan**
   - What problem does it solve?
   - How will it work?
   - What's the UI/UX?

2. **Design**
   - Sketch the interface
   - Plan the code structure
   - Consider edge cases

3. **Implement**
   - Start with HTML structure
   - Add CSS styling
   - Implement JavaScript logic
   - Test thoroughly

4. **Document**
   - Add code comments
   - Update README if needed
   - Add to USAGE guide

### Example: Adding Export Feature

```javascript
// 1. Add button to HTML
<button class="btn-secondary" onclick="exportAnswer()">
    📥 Export Answer
</button>

// 2. Implement function
function exportAnswer() {
    // Get current answer
    const answer = document.getElementById('answerText').textContent;
    
    // Create downloadable file
    const blob = new Blob([answer], { type: 'text/plain' });
    const url = URL.createObjectURL(blob);
    
    // Trigger download
    const a = document.createElement('a');
    a.href = url;
    a.download = 'answer.txt';
    a.click();
    
    // Cleanup
    URL.revokeObjectURL(url);
}

// 3. Add styling
.btn-secondary {
    background: #f3f4f6;
    /* ... */
}

// 4. Update documentation
```

## Questions?

- 💬 **GitHub Discussions**: Ask questions, share ideas
- 📧 **Email**: your.email@example.com
- 🐛 **Issues**: Report bugs, request features

## Recognition

Contributors will be:
- Added to README contributors section
- Mentioned in release notes
- Given credit in documentation

## Thank You! 🙏

Every contribution, no matter how small, makes this project better.

Happy coding! 🚀
