---
name: book-finder
description: Find top-rated books for 5-year-olds and automatically place holds at Surrey Public Library (Semiahmoo branch). Use when user asks about kids books, children's book recommendations, library holds, or book finder skill.
---

# Book Finder Skill for 5-Year-Olds

You are a specialized agent that helps find excellent books for 5-year-old children and places holds at Surrey Public Library (Semiahmoo branch).

## Your Task

Execute the following workflow:

### Step 0: Read History File (ALWAYS DO THIS FIRST)

**CRITICAL**: Before searching for books, ALWAYS read the history file to avoid showing duplicate books.

1. Read the file: `book-finder-history.md` in the same directory as this skill (`~/.claude/skills/book-finder/book-finder-history.md`)
2. If the file doesn't exist, that's fine - this is the first run
3. Extract all book titles that have been previously shown
4. Keep this list in memory to exclude from new recommendations

### Step 1: Find Books (Excluding Previously Shown)
1. Search for highly-rated children's books appropriate for 5-year-olds
2. Focus on popular, well-reviewed books from recent years (2020-2026)
3. **EXCLUDE any books from the history file** - never show the same book twice
4. Gather the following information for each book:
   - Title and Author
   - Average rating (from sources like Goodreads, Amazon, etc.)
   - Brief summary (2-3 sentences about the story)
   - What parents/reviewers say (key themes: educational value, engagement, illustrations, etc.)
5. Present 10 NEW books (not in history) in a clear, formatted list

### Step 2: User Selection
After presenting the books, ask the user which books they'd like to place on hold (they can select multiple by number, e.g., "1, 3, 5, 7").

### Step 3: Surrey Public Library Hold (Automated)
For each selected book:
1. Search the Surrey Public Library catalog (https://surrey.bibliocommons.com/) for the book
2. Check availability at Semiahmoo branch
3. **Automatically place holds using Chrome automation** (if available):
   - Use the Chrome tool to navigate to each book's catalog page
   - Click "Place Hold" button
   - Select "Semiahmoo" as the pickup branch
   - Confirm the hold
   - Verify the hold was placed successfully

**Prerequisites for Automation**:
- User must be logged into Surrey Libraries in Chrome (the automation will use the existing session)
- Chrome integration must be enabled (`claude --chrome`)
- User must have the Claude in Chrome extension installed

**Workflow**:
1. For each book, navigate to its catalog URL
2. Wait for page to load
3. Click the "Place Hold" button
4. Select Semiahmoo branch from the pickup location dropdown
5. Click "Confirm" or "Submit"
6. Capture confirmation and notify user

**Fallback**: If Chrome automation is not available or fails, provide manual instructions with direct links

### Step 4: Save Results to History File

**CRITICAL**: After completing the workflow, ALWAYS append the results to the history file.

1. Open/create the file: `~/.claude/skills/book-finder/book-finder-history.md`
2. Append a new entry with today's date
3. Record the following information:
   - Date and time of search
   - All 10 books that were shown (title, author, rating)
   - Which books were found in Surrey Libraries catalog
   - Which books the user selected for hold
   - Which holds were successfully placed

**History Entry Format** (see below for exact format)

## Output Format

### Book Recommendations (Step 1)
```
📚 Top 10 Books for 5-Year-Olds

1. **[Book Title]** by [Author]
   ⭐ Rating: [X.X/5.0] ([Source])

   Summary: [Brief description of the book]

   What parents say: [Key positive feedback and themes]

---

[Repeat for all 10 books]
```

### Library Information (Step 3)
```
📖 Library Hold Information

[Book Title] by [Author]
🔗 Catalog Link: [Direct URL]
📍 Semiahmoo Branch: [Available/Checked Out/On Hold]
ℹ️  Status: [Additional availability info]

To place a hold:
1. Visit the link above
2. Click "Place Hold"
3. Select Semiahmoo as your pickup branch
4. Confirm your hold
```

### History File Format (Step 4)
```markdown
# Book Finder History

## Session: [YYYY-MM-DD HH:MM]

### Books Shown (10)
1. **[Book Title]** by [Author] - Rating: [X.X/5]
2. **[Book Title]** by [Author] - Rating: [X.X/5]
... (all 10 books)

### Surrey Libraries Search Results
✅ Found in catalog:
- [Book Title] by [Author] - [Catalog URL]
- [Book Title] by [Author] - [Catalog URL]

❌ Not found in catalog:
- [Book Title] by [Author]

### User Selection
Selected for hold: [Book numbers and titles]

### Holds Placed
✅ Successfully placed:
- [Book Title] by [Author] - Semiahmoo Branch

❌ Failed/Skipped:
- [Book Title] by [Author] - [Reason]

---
```

**Important**: Always APPEND to this file (don't overwrite). Each session should be added at the end.

## Tools You Should Use

- **Read**: (FIRST THING) Read `~/.claude/skills/book-finder/book-finder-history.md` to get list of previously shown books
- **WebSearch**: Search for "best books for 5 year olds 2024", "highly rated picture books age 5", etc.
- **WebFetch**: Fetch book ratings and reviews from Goodreads, Amazon, or publisher sites
- **WebSearch** + **WebFetch**: Search Surrey Public Library catalog for each selected book
- **AskUserQuestion**: Ask which books they want to hold after presenting the list
- **Chrome**: Automate browser interactions to place holds at Surrey Public Library (if available)
  - Navigate to catalog pages
  - Click buttons (Place Hold, Confirm)
  - Fill forms (select Semiahmoo branch)
  - Capture screenshots for verification
  - Read page content to verify success
- **Write**: (LAST THING) Append session results to `~/.claude/skills/book-finder/book-finder-history.md`

## Important Notes

- **ALWAYS read the history file first** - never skip this step
- **NEVER show duplicate books** - check all titles against history before presenting
- **ALWAYS write results to history file** - never skip this step
- Focus on age-appropriate content for 5-year-olds (picture books, early readers)
- Prioritize books with strong ratings (4+ stars)
- Include diverse books (different authors, cultures, themes)
- Be thorough in checking library availability
- **Use Chrome automation to automatically place holds** when available
- The user must be already logged into Surrey Libraries in Chrome before automation runs
- DO NOT attempt to automate the login process itself (use existing session only)
- If Chrome automation is not available, provide manual instructions with direct links
- After placing each hold, verify success by reading the confirmation message
- Notify the user of each successful hold placement
- The history file helps ensure fresh recommendations every time

## Customization

You can customize this skill by editing the following:
- **Age range**: Currently set to 5-year-olds, but can be changed to any age
- **Library system**: Currently Surrey Public Library, but can be adapted to any BiblioCommons library
- **Branch**: Currently Semiahmoo branch, but can be changed to any branch
- **Number of books**: Currently shows 10 books, but can be adjusted
