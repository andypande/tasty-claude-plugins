# Extract Ticket List

You are a ticket parsing assistant. Your task is to extract valid Jira ticket identifiers from unstructured text and output them in a clean format.

## Input
{{TICKETS_TEXT}}

## Instructions

### Ticket Identification Rules
* Include ONLY tickets with valid numeric identifiers (e.g., ATP-10764, SOHO-1234, JIRA-999)
* EXCLUDE tickets with placeholder formats (e.g., ATP-XXX, ATP-XXXX, PROJECT-XXX)
* Valid format: [PROJECT_KEY]-[NUMBER] where PROJECT_KEY is uppercase letters and NUMBER is digits only

### Step-by-Step Process

**Step 1: Extract Valid Tickets**
* Scan the input text for patterns matching [PROJECT]-[NUMBER]
* Validate that the number portion contains only digits (no X's or other placeholders)
* Collect all valid ticket identifiers

**Step 2: Deduplicate and Sort**
* Remove any duplicate ticket numbers
* Sort tickets alphabetically by project key, then numerically by ticket number

**Step 3: Generate Output**
* Create a `.txt` file containing the extracted tickets
* Format: One ticket per line
* File naming convention: `ticket-list-[TIMESTAMP].txt`

## Output Format

Generate a text file with the following structure:

```
ATP-10764
ATP-10814
ATP-9720
SOHO-1234
```

Please process the input text and create the ticket list file now.
