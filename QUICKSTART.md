# Quick Start Guide: Using This Repository with GitHub Copilot

## Overview
This NetSuite code generation repository is optimized for GitHub Copilot and Codex to help you quickly generate:
- SuiteScript 2.x code
- PDF generation templates and logic
- ERP automation utilities

## Setup

1. **Open in VS Code with Copilot Extension**
   - Ensure GitHub Copilot extension is installed
   - Open this repository folder in VS Code
   - Copilot will automatically reference the context from `.github/copilot-instructions.md`

2. **File Structure**
   ```
   src/
     scripts/          # SuiteScript files
     pdf/              # PDF generation code
     utils/            # Utility functions
     types/            # Type definitions
   docs/               # Documentation
   .github/            # GitHub-specific configs
   ```

## Using Copilot to Generate Code

### Example 1: Generate a Client-Side Validation Script
```
// Open: src/scripts/client-side/
// Open Copilot Chat (Ctrl+I or Cmd+I)
// Prompt: Create a SuiteScript 2.x client-side script that validates a custom email field and shows an error if the format is invalid
```

### Example 2: Generate a PDF Generator
```
// Open: src/pdf/generators/
// Open Copilot Chat
// Prompt: Create a PDF generator function that:
// - Takes invoice data as input
// - Uses the FreeMarker template at src/pdf/templates/invoice.ftl
// - Returns a PDF file
// - Includes proper error handling
```

### Example 3: Generate a REST API Helper
```
// Open: src/utils/api-helpers/
// Open Copilot Chat
// Prompt: Create a helper function that makes REST API calls to NetSuite with:
// - Proper authentication
// - Error handling
// - Logging
// - Support for both GET and POST requests
```

## Copilot Tips

### 1. Reference Similar Files
When prompting Copilot, reference similar files in the repo:
```
"Create a function similar to the pattern in src/utils/logger.js but for API calls"
```

### 2. Include JSDoc Comments
Ask Copilot to include comprehensive JSDoc:
```
"Generate SuiteScript code with complete JSDoc comments for all functions"
```

### 3. Error Handling
Always request error handling:
```
"Add proper try-catch blocks and log all errors using the logger utility"
```

### 4. Type Safety
Request type definitions:
```
"Include JSDoc @param and @returns types for all functions"
```

## Keyboard Shortcuts

- **Copilot Chat**: `Ctrl+I` (Windows/Linux) or `Cmd+I` (Mac)
- **Inline Completion**: `Tab` to accept, `Esc` to dismiss
- **Regenerate**: `Alt+[` or `Alt+]` to cycle through suggestions

## Best Practices

1. **Be Specific**: Tell Copilot what type of script (client-side, server-side, scheduled)
2. **Reference Context**: Mention related files or patterns in the repo
3. **Request Standards**: Ask for JSDoc, error handling, and logging
4. **Review Generated Code**: Always review and test code before deployment
5. **Follow Repository Conventions**: Use naming conventions from `.github/copilot-instructions.md`

## PDF Generation Workflow

1. **Create FreeMarker Template** in `src/pdf/templates/`
2. **Create Generator Function** in `src/pdf/generators/`
3. **Create Helper Functions** in `src/pdf/helpers/` if needed
4. **Test with Sample Data** in `src/pdf/examples/`

## Testing Your Generated Code

1. Deploy to NetSuite development account
2. Test with sample data
3. Check logs for any errors
4. Iterate and refine

## Common Patterns

See `.github/copilot-instructions.md` for:
- SuiteScript 2.x module pattern
- Error handling pattern
- Search pattern
- Record manipulation pattern
- PDF generation pattern

## Documentation

- `README.md` - Project overview
- `docs/PATTERNS.md` - Common code patterns
- `docs/PDF_GENERATION.md` - PDF generation guide
- `docs/API_REFERENCE.md` - NetSuite API reference
- `.github/copilot-instructions.md` - Copilot context and standards

## Getting Help

1. Check the documentation files
2. Review similar examples in the repository
3. Use Copilot Chat with specific questions
4. Refer to `.github/copilot-instructions.md` for coding standards

