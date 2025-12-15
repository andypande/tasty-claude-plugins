# /add-release-tickets - Complete Command System

## COMMAND DEFINITION

### Command Trigger
`/add-release-tickets {RELEASE_VERSION} {TICKET_FILE}`

### Command Description
Automatically adds specified Jira tickets to a release version. Finds the release by version number and reads tickets from an uploaded file.

### Parameters
1. **RELEASE_VERSION** (required): Version number like `0.130.0`, `0.130.x`, or `0.130`
2. **TICKET_FILE** (required): Path to uploaded file containing ticket list (one ticket per line)

### Example Usage
```
/add-release-tickets 0.130.0 /mnt/user-data/uploads/tickets.txt
```

---

## CRITICAL RULES

⚠️ **ONLY add tickets explicitly listed in the provided file**
⚠️ **DO NOT add any other tickets to the release**
⚠️ **DO NOT make exploratory edits or modifications**
⚠️ **DO NOT add EPIC stories, only individual tickets and bugs**
⚠️ **DO NOT query the release to see what else might be in it**

---

## CONFIGURATION

- **CLOUD_ID**: `d7353d2a-3453-4178-a969-3a0e3a80e68a` (tastytrade Jira)
- **PROJECT**: `ATP` (Application Trading Platforms)
- **TICKET_FILE_LOCATION**: `/mnt/user-data/uploads/` (where user uploads are stored)

---

## COMMAND EXECUTION FLOW

When a user invokes `/add-release-tickets {RELEASE_VERSION} {TICKET_FILE}`, execute these steps in order:

---

## STEP 0: Parse Parameters and Read Ticket File

### 0.1: Extract Parameters
1. Extract **RELEASE_VERSION** from first parameter (e.g., `0.130.0`)
2. Extract **TICKET_FILE** path from second parameter
3. If TICKET_FILE is just a filename (e.g., `tickets.txt`), prepend `/mnt/user-data/uploads/`

### 0.2: Read Ticket File
1. Use the `view` tool to read the ticket file:
   ```
   view({
     path: "{TICKET_FILE_PATH}",
     description: "Reading ticket list for release {RELEASE_VERSION}"
   })
   ```

2. **If file not found:**
   - Display: `❌ Could not find ticket file: {TICKET_FILE}`
   - Suggest: "Please ensure the file is uploaded and provide the correct path"
   - List available files in `/mnt/user-data/uploads/` using `view` tool
   - STOP execution

3. **If file found:**
   - Parse file contents line by line
   - Store raw ticket list for validation
   - Continue to Step 0.3

### 0.3: Find Release Version ID
1. Construct JQL query with multiple version name format variations:
   ```javascript
   searchJiraIssuesUsingJql({
     cloudId: "d7353d2a-3453-4178-a969-3a0e3a80e68a",
     jql: 'project = ATP AND fixVersion in ("Web v{RELEASE_VERSION}", "v{RELEASE_VERSION}", "{RELEASE_VERSION}")',
     fields: ["key", "fixVersions"],
     maxResults: 1
   })
   ```
   Replace `{RELEASE_VERSION}` with the user's input (e.g., `0.130.0`)

2. Extract version information from results:
   - **Version ID**: `results.issues[0].fields.fixVersions[0].id`
   - **Version Name**: `results.issues[0].fields.fixVersions[0].name`

3. **If version found:**
   - Display: `✅ Found release: {VERSION_NAME} (ID: {VERSION_ID})`
   - Display: `📄 Read {LINE_COUNT} lines from ticket file`
   - Continue to Step 1

4. **If version NOT found:**
   - Display: `❌ Could not find release version {RELEASE_VERSION} in Jira`
   - Suggest: "Please verify the version number or check if the release exists in Jira"
   - STOP execution

---

## STEP 1: Validate Ticket List

### 1.1: Parse Tickets from File
1. Split file contents by newlines
2. Trim whitespace from each line
3. Remove empty lines
4. Remove comment lines (starting with `#` or `//`)

### 1.2: Validate Each Ticket
For each line in the file:

**Valid ticket format:**
- Must match pattern: `ATP-` followed by one or more digits
- Examples: `ATP-10764`, `ATP-9720`, `ATP-10814`

**Invalid formats to exclude:**
- `ATP-XXX`, `ATP-XXXX` (placeholders)
- `ATP-` without numbers
- Lines not starting with `ATP-`
- EPIC stories (unless specifically requested)
- Empty lines or whitespace-only lines

### 1.3: Create Classification Lists
- **valid_tickets**: List of tickets that pass validation
- **excluded_tickets**: List of tickets that failed validation with reasons

### 1.4: Display Validation Results
```
Validation Complete:
- Total lines in file: {TOTAL_COUNT}
- Valid tickets to process: {VALID_COUNT}
- Excluded tickets: {EXCLUDED_COUNT}

[If any excluded tickets:]
⚠️ Excluded Tickets:
- {TICKET}: {REASON}
  (e.g., "- ATP-XXX: Invalid format (placeholder)")
```

### 1.5: Handle Validation Outcomes

**If no valid tickets:**
- Display: `❌ No valid tickets to process from file`
- Show excluded tickets and reasons
- STOP execution

**If valid tickets exist:**
- Display: `Ready to add {VALID_COUNT} tickets to {VERSION_NAME}. Proceed? (yes/no)`
- Wait for user confirmation
- If user types "no" or cancels: Display "Operation cancelled by user" and STOP
- If user types "yes": Continue to Step 2

---

## STEP 2: Add Tickets to Release

### 2.1: Initialize Tracking
Create these tracking lists:
- **successful**: Tickets successfully added to release
- **failed**: Tickets that failed with error messages

### 2.2: Process Each Ticket
For EACH ticket in **valid_tickets**:

**a. Display Progress**
```
Processing {TICKET_KEY}...
```

**b. Execute Jira Update**
```javascript
editJiraIssue({
  cloudId: "d7353d2a-3453-4178-a969-3a0e3a80e68a",
  fields: {"fixVersions": [{"id": "{VERSION_ID}"}]},
  issueIdOrKey: "{TICKET_KEY}"
})
```

**c. Handle Success**
- Add ticket to **successful** list
- Display: `✅ {TICKET_KEY} - Added to release`

**d. Handle Failure (First Attempt)**
- Wait 1 second
- Retry the operation once
- If retry succeeds: treat as success (step c)
- If retry fails: continue to step e

**e. Handle Failure (After Retry)**
- Add ticket to **failed** list with error message
- Display: `❌ {TICKET_KEY} - Failed: {ERROR_MESSAGE}`
- Continue to next ticket (DO NOT stop processing)

### 2.3: Complete Processing
After all tickets processed, continue to Step 3

---

## STEP 3: Display Completion Summary

### 3.1: Generate Summary Report
Display in this exact format:

```
═══════════════════════════════════════
COMPLETION SUMMARY
═══════════════════════════════════════

Release Information:
- Version: {VERSION_NAME}
- Version ID: {VERSION_ID}
- Project: ATP

Ticket File Information:
- File: {TICKET_FILE_NAME}
- Total lines: {TOTAL_LINES}

Ticket Processing Results:
- Valid tickets processed: {VALID_COUNT}
- Successfully added: {SUCCESS_COUNT}
- Failed: {FAILED_COUNT}
- Excluded (invalid format): {EXCLUDED_COUNT}

✅ Successfully Added Tickets:
{List each successful ticket on a new line}
- ATP-10764
- ATP-9720
- ATP-10814

[If any failed tickets:]
❌ Failed Tickets:
{List each failed ticket with error message}
- ATP-9999: Ticket not found
- ATP-8888: Permission denied

[If any excluded tickets:]
⚠️ Excluded Tickets:
{List each excluded ticket with reason}
- ATP-XXX: Invalid format (placeholder)
- Invalid text: Not in ATP-XXXXX format

═══════════════════════════════════════
```

### 3.2: Add Closing Message

**If all tickets successful:**
```
🎉 All tickets successfully added to the release!
```

**If some tickets failed:**
```
⚠️ Some tickets could not be added. Please review the failed tickets above and add them manually if needed.
```

**If all tickets failed:**
```
❌ No tickets were added to the release. Please review the errors above and try again.
```

---

## ERROR HANDLING

### File Errors

**File Not Found**
- Message: `Could not find ticket file: {TICKET_FILE}`
- Action: List files in `/mnt/user-data/uploads/` directory
- Suggest: Check filename and path
- STOP execution

**File Empty**
- Message: `Ticket file is empty: {TICKET_FILE}`
- Action: STOP execution

**File Read Error**
- Message: `Error reading file: {ERROR_DETAILS}`
- Action: STOP execution

### Version Errors

**Version Not Found**
- Message: `Could not find release version {VERSION} in Jira ATP project`
- Suggestion: "Please verify the version number or check if the release exists in Jira"
- Action: STOP execution

### Ticket Errors

**Ticket Not Found**
- Message: `Ticket {TICKET_KEY} does not exist`
- Action: Mark as failed, continue with remaining tickets

**Permission Error**
- Message: `No permission to edit ticket {TICKET_KEY}`
- Action: Mark as failed, continue with remaining tickets

**API Error**
- Message: `API error: {ERROR_DETAILS}`
- Action: Retry once, if still fails mark as failed, continue

### User Cancellation

**User Says "No"**
- Message: `Operation cancelled by user`
- Action: STOP execution, do not process any tickets

---

## TICKET FILE FORMAT

### Supported Formats

**Basic Format (one ticket per line):**
```
ATP-10764
ATP-9720
ATP-10814
ATP-11306
```

**With Comments:**
```
# Sprint 45 tickets
ATP-10764  # Bug fix
ATP-9720   # Feature enhancement
ATP-10814

// These are critical bugs
ATP-11306
```

**With Blank Lines:**
```
ATP-10764

ATP-9720

ATP-10814
```

### File Types Supported
- `.txt` - Plain text files
- `.csv` - Comma-separated (takes first column)
- `.md` - Markdown files
- Any text-based file

### Invalid Entries (Will Be Excluded)
- `ATP-XXX` - Placeholder tickets
- `ATP-XXXX` - Placeholder tickets
- `INVALID` - Wrong format
- Empty lines - Ignored
- Comments starting with `#` or `//` - Ignored

---

## EXAMPLE EXECUTION

### Example 1: Basic Usage

**User uploads file `sprint-45-tickets.txt` containing:**
```
ATP-10764
ATP-9720
ATP-10814
ATP-XXX
```

**User runs:**
```
/add-release-tickets 0.130.0 sprint-45-tickets.txt
```

**Claude executes:**

```
Reading ticket file...
✅ Found release: Web v0.130.0 (ID: 14564)
📄 Read 4 lines from ticket file

Validation Complete:
- Total lines in file: 4
- Valid tickets to process: 3
- Excluded tickets: 1

⚠️ Excluded Tickets:
- ATP-XXX: Invalid format (placeholder)

Ready to add 3 tickets to Web v0.130.0. Proceed? (yes/no)
```

**User types:** `yes`

**Claude continues:**
```
Processing tickets...

Processing ATP-10764...
✅ ATP-10764 - Added to release

Processing ATP-9720...
✅ ATP-9720 - Added to release

Processing ATP-10814...
✅ ATP-10814 - Added to release

═══════════════════════════════════════
COMPLETION SUMMARY
═══════════════════════════════════════

Release Information:
- Version: Web v0.130.0
- Version ID: 14564
- Project: ATP

Ticket File Information:
- File: sprint-45-tickets.txt
- Total lines: 4

Ticket Processing Results:
- Valid tickets processed: 3
- Successfully added: 3
- Failed: 0
- Excluded (invalid format): 1

✅ Successfully Added Tickets:
- ATP-10764
- ATP-9720
- ATP-10814

⚠️ Excluded Tickets:
- ATP-XXX: Invalid format (placeholder)

═══════════════════════════════════════

🎉 All tickets successfully added to the release!
```

---

### Example 2: With Full File Path

**User runs:**
```
/add-release-tickets 0.130.0 /mnt/user-data/uploads/release-tickets.txt
```

Claude processes with the full path provided.

---

### Example 3: File Not Found

**User runs:**
```
/add-release-tickets 0.130.0 nonexistent.txt
```

**Claude responds:**
```
❌ Could not find ticket file: /mnt/user-data/uploads/nonexistent.txt

Available files in uploads directory:
- sprint-45-tickets.txt
- release-notes.md
- bug-list.txt

Please ensure the file is uploaded and provide the correct filename.
```

---

### Example 4: Version Not Found

**User runs:**
```
/add-release-tickets 9.999.9 tickets.txt
```

**Claude responds:**
```
Reading ticket file...
📄 Read 5 lines from ticket file

Searching for release version 9.999.9...
❌ Could not find release version 9.999.9 in Jira

Please verify the version number or check if the release exists in Jira.
```

---

## USAGE GUIDE

### Quick Start

1. **Prepare your ticket file**
   - Create a text file with one ticket per line
   - Name it something like `tickets.txt` or `sprint-45.txt`

2. **Upload the file**
   - Drag and drop into Claude chat
   - Or use the attachment button

3. **Run the command**
   ```
   /add-release-tickets 0.130.0 tickets.txt
   ```

4. **Confirm and done!**
   - Review the validation results
   - Type `yes` to confirm
   - Check the completion summary

### Tips for Ticket Files

**✅ Good Practices:**
- One ticket per line
- Use comments to organize (`# Section name`)
- Remove placeholder tickets before uploading
- Keep file format simple (plain text)

**❌ Avoid:**
- Multiple tickets per line
- Invalid ticket formats
- Mixing different projects (non-ATP tickets)
- Binary or complex file formats

### Common Workflows

**Daily Release:**
```
1. Export tickets from Jira to file
2. Upload file to Claude
3. Run: /add-release-tickets 0.130.0 jira-export.txt
4. Confirm and verify
```

**Sprint Planning:**
```
1. Create sprint-XX-tickets.txt with planned tickets
2. Upload to Claude
3. Run: /add-release-tickets 0.130.x sprint-XX-tickets.txt
4. Review summary
```

**Hotfix Release:**
```
1. Create hotfix-tickets.txt with urgent fixes
2. Upload to Claude
3. Run: /add-release-tickets 0.129.1 hotfix-tickets.txt
4. Verify all added
```

---

## ADVANCED FEATURES

### Batch Processing
The command handles large ticket lists efficiently:
- Processes tickets one by one
- Continues on individual failures
- Provides detailed progress updates

### Validation Intelligence
Automatically detects and excludes:
- Placeholder tickets (ATP-XXX)
- Invalid formats
- Empty lines
- Comment lines

### Error Recovery
- Retries failed operations once
- Continues processing remaining tickets
- Reports all failures at the end

### Detailed Reporting
- Shows what was added
- Shows what failed (and why)
- Shows what was excluded (and why)
- Provides file statistics

---

## TECHNICAL SPECIFICATIONS

### File Reading
- Tool: `view` from Filesystem tools
- Location: `/mnt/user-data/uploads/`
- Supported encodings: UTF-8, ASCII
- Max file size: Reasonable text file sizes

### Jira Integration
- API: Atlassian MCP Connector
- Cloud ID: `d7353d2a-3453-4178-a969-3a0e3a80e68a`
- Project: ATP
- Operation: `editJiraIssue` with `fixVersions` field

### Version Search
- Query type: JQL
- Search patterns: Multiple format variations
- Returns: First matching version with ID

### Ticket Processing
- Method: Sequential (one at a time)
- Retry logic: One retry on failure
- Error handling: Continue on failure

---

## SAFETY FEATURES

### Input Validation
✅ Validates release version exists
✅ Validates file exists and is readable
✅ Validates each ticket format
✅ Excludes invalid tickets with reasons

### User Confirmation
✅ Shows exactly what will be processed
✅ Requires explicit "yes" to proceed
✅ Allows cancellation at any time

### No Side Effects
✅ Only processes tickets from file
✅ Only updates fixVersions field
✅ No exploratory queries
✅ No modifications to other tickets

### Comprehensive Logging
✅ Shows every ticket processed
✅ Reports all successes
✅ Reports all failures with reasons
✅ Reports all exclusions with reasons

### Error Handling
✅ Graceful handling of missing files
✅ Graceful handling of missing versions
✅ Graceful handling of missing tickets
✅ Continues processing on individual failures

---

## TROUBLESHOOTING

### "File not found"
**Problem:** Claude can't find your ticket file
**Solution:**
1. Make sure file is uploaded (drag and drop into chat)
2. Check filename spelling
3. Try using just the filename (not full path)
4. Check available files with `view` tool

### "Version not found"
**Problem:** Release version doesn't exist in Jira
**Solution:**
1. Verify version number format (0.130.0)
2. Check version exists in Jira
3. Try with exact version number
4. Try with "Web v" prefix explicitly

### "All tickets excluded"
**Problem:** All tickets in file are invalid
**Solution:**
1. Check ticket format: must be ATP-XXXXX
2. Remove placeholder tickets (ATP-XXX)
3. Ensure one ticket per line
4. Remove any non-ticket text

### "Permission denied"
**Problem:** Can't edit certain tickets
**Solution:**
1. Verify you have edit permissions in Jira
2. Check tickets aren't locked
3. Verify you're logged into correct Jira instance

### "Some tickets failed"
**Problem:** Individual tickets couldn't be added
**Solution:**
1. Check failed tickets exist in Jira
2. Verify ticket numbers are correct
3. Try adding failed tickets manually
4. Review error messages in summary

---

## BEST PRACTICES

### File Preparation
1. **Export from Jira** - Use Jira's export feature
2. **Clean the data** - Remove headers, footers, extra columns
3. **One ticket per line** - Keep it simple
4. **Add comments** - Use `#` for organization
5. **Review before upload** - Check for placeholders

### Command Usage
1. **Test with small lists first** - Verify it works
2. **Review validation results** - Check excluded tickets
3. **Confirm thoughtfully** - Make sure it's correct
4. **Check completion summary** - Verify all added
5. **Verify in Jira** - Double-check the release

### Error Management
1. **Note failed tickets** - Add them manually
2. **Review exclusions** - Understand why they were skipped
3. **Fix issues** - Update file if needed
4. **Rerun if necessary** - Safe to run multiple times

### Team Collaboration
1. **Share ticket files** - Keep team synchronized
2. **Document process** - Train new team members
3. **Standardize format** - Use consistent file structure
4. **Review together** - Verify before confirmation

---

## IMPORTANT REMINDERS

1. **NEVER** add tickets not in the provided file
2. **NEVER** query the release to explore other tickets
3. **ALWAYS** read from the uploaded file
4. **ALWAYS** validate ticket formats before processing
5. **ALWAYS** confirm with user before making changes
6. **ALWAYS** provide detailed completion summary
7. **ALWAYS** retry failed operations once
8. **ALWAYS** continue processing remaining tickets after failures
9. **ALWAYS** report what was added, failed, and excluded
10. **ALWAYS** maintain safety and transparency

---

## COMMAND SUMMARY

**Purpose:** Add Jira tickets from a file to a release version

**Input:** Release version number + ticket file path

**Process:**
1. Read ticket file
2. Find release version
3. Validate tickets
4. Confirm with user
5. Add tickets to release
6. Report results

**Output:** Detailed completion summary

**Safety:** Multiple validation layers, user confirmation, comprehensive reporting

---

## VERSION HISTORY

**v2.0** - File-based input, dual parameters
- Added file reading capability
- Updated to accept two parameters
- Enhanced validation and reporting
- Improved error handling

**v1.0** - Manual ticket list input
- Single parameter (version)
- Manual ticket input
- Basic validation

---

**END OF COMMAND DEFINITION**

---

**Ready to use! Upload this file to your Claude project, then run:**
```
/add-release-tickets 0.130.0 tickets.txt
```

🚀 Automated release management at your fingertips!
