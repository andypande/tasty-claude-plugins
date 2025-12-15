# Generate Release Summary

## Objective
Generate a clear, concise release summary based on tickets in a specific Jira release version.

## Critical Rules
- ONLY include tickets that are assigned to the specified release version
- DO NOT use emojis in the output
- Keep language clear and accessible for both technical and non-technical audiences
- Avoid overly wordy descriptions

## Task Details

### Release Information
* Release Version ID: {{RELEASE_VERSION_ID}}
* Release Name: {{RELEASE_NAME}}
* Project: ATP

## Step-by-Step Process

### Step 1: Retrieve Release Tickets
* Use Atlassian MCP to query all tickets in the specified release version
* Retrieve ticket summaries, descriptions, issue types, and priorities
* Use JQL: `project = ATP AND fixVersion = {{RELEASE_VERSION_ID}}`

### Step 2: Analyze and Categorize
Review all tickets and group them into logical categories such as:
* New Features
* Enhancements
* Bug Fixes
* Technical Improvements
* Performance Improvements
* UI/UX Changes
* Desktop/Mobile Parity
* Platform-specific changes (Active Trader, Recurring Investments, etc.)

Choose categories that make sense for the specific tickets in this release.

### Step 3: Create Release Summary
Generate a summary with the following structure:

```
# [Release Name] Release Summary

@web-stakeholders [Release Name] is ready for testing. The release tickets can be found here 
Claude summary below cc: @web_trading_owners @caim-frontend @merts_team_frontend

## TL;DR
[1-2 sentence high-level overview of what this release includes - focus on business value and major themes]

---

__[Category Name 1]__

* **[Feature/Fix Name]** - [Brief, clear description of what it does and why it matters]
  * [TICKET-ID]

* **[Feature/Fix Name]** - [Brief description]
  * [TICKET-ID]

__[Category Name 2]__

* **[Feature/Fix Name]** - [Brief description]
  * [TICKET-ID]

[Continue for all categories...]

---

**Total Items: [X] tickets**
**Release Version: [Release Name] (ID: [Version ID])**
```

## Writing Guidelines

### Header Announcement
* Always start with the stakeholder notification line
* Include the release name/version
* Use standard team mentions: @web-stakeholders, @web_trading_owners, @caim-frontend, @merts_team_frontend
* Include placeholder text "The release tickets can be found here" (team will add actual link)

### TL;DR Section
* Keep to 1-2 sentences maximum
* Focus on main themes and business value
* Avoid technical jargon
* Example: "This release focuses on desktop parity improvements, Active Trader enhancements, recurring investments features, critical bug fixes for login issues and chart errors, and technical improvements for code quality and maintainability."

### Feature/Fix Descriptions
* Start with a clear, action-oriented name in bold
* Follow with a brief explanation (10-20 words)
* Focus on user impact, not technical implementation
* Use plain language that non-engineers can understand
* Mark high-priority items with "(High Priority)" suffix

**Good Examples:**
* Recent Symbols List - Added quick access to recently viewed symbols above the watchlist for faster navigation
* Login Loop Fix - Resolved infinite login/logout loop that occurred when account API calls failed
* Chart Code Refactoring - Restructured DxChart codebase for better maintainability (no user-facing changes)

**Bad Examples (Too Technical):**
* NPE Fix - Fixed NullPointerException in RiskCalculator.java line 247
* Refactor - Moved files and removed dead code

**Bad Examples (Too Wordy):**
* Recent Symbols Feature - This feature implements a comprehensive recent symbols tracking system that maintains a history of all symbols that the user has recently viewed or interacted with, displaying them in a convenient list format above the main watchlist component for quick and easy access

## Formatting Rules
* NO emojis anywhere in the document
* Use **underlined bold** (\_\_text\_\_) for main section headers (Category Names)
* Use **bold** (\*\*text\*\*) for feature/fix names within sections
* Use bullet points with bold feature names
* Include ticket IDs under each item (indented with proper spacing)
* Keep descriptions concise (under 25 words per item)
* Use present tense for features ("Added", "Fixed", "Improved")
* Group related items together logically
* Separate sections with blank lines for readability

## Output Format
Provide the complete release summary in markdown format, ready to be copied and shared with stakeholders.

## Usage Instructions
When using this command, provide:
1. Release Version ID (e.g., 14564)
2. Release Name (e.g., Web v0.130.0)

The command will automatically:
1. Query Jira for all tickets in the release
2. Categorize and organize the tickets
3. Generate a formatted release summary
4. Include all required stakeholder mentions and formatting
