# Setup Guide - Children's Book Finder Skill

Complete guide to installing and configuring the book finder skill for Claude Code.

## Quick Start (Without Chrome Automation)

1. **Install the skill**:
   ```bash
   mkdir -p ~/.claude/skills/book-finder
   cd ~/.claude/skills/book-finder
   curl -O https://raw.githubusercontent.com/aupsy/childrens-book-finder/main/SKILL.md
   curl -O https://raw.githubusercontent.com/aupsy/childrens-book-finder/main/book-finder-history.md
   ```

2. **Use it**:
   ```
   Ask Claude: "Find books for my 5-year-old"
   ```

That's it! The skill works immediately. You'll get book recommendations and manual links to place library holds.

---

## Advanced Setup (With Chrome Automation)

Follow these steps to enable automatic library hold placement.

### Step 1: Install Chrome Extension

1. Open Google Chrome
2. Go to the [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude-in-chrome/bklegmhnjbjdnfhhfeoglaohajdjidef) page
3. Click "Add to Chrome"
4. Confirm the installation

**Version Required**: v1.0.36 or later

### Step 2: Verify Claude Code Version

Make sure you have Claude Code v2.0.73 or later:

```bash
claude --version
```

If you need to update:
```bash
npm install -g @anthropics/claude-code
```

### Step 3: Enable Chrome Integration

Start Claude Code with Chrome integration:

```bash
claude --chrome
```

This enables browser automation features.

### Step 4: Log Into Your Library

**Important**: Do this BEFORE running the book finder skill:

1. Open Google Chrome
2. Navigate to your library's website (e.g., https://surrey.bibliocommons.com)
3. Click "Sign In" (usually top right)
4. Enter your library card number and PIN
5. Make sure you're successfully logged in
6. Keep Chrome open

**Note**: The skill will use your logged-in session to place holds. Your credentials are never stored or handled by Claude.

### Step 5: Test the Skill

Ask Claude:
```
Find books for my 5-year-old
```

Or use the direct command:
```
/book-finder
```

The skill will:
1. Show you 10 top-rated books for 5-year-olds
2. Ask which ones you want
3. Automatically place holds at your preferred branch
4. Confirm each successful hold

---

## Installation Options

### Option 1: Manual Copy (Recommended)

```bash
# Clone the repository
git clone https://github.com/aupsy/childrens-book-finder.git

# Copy to Claude skills directory
mkdir -p ~/.claude/skills/book-finder
cp childrens-book-finder/SKILL.md ~/.claude/skills/book-finder/
cp childrens-book-finder/book-finder-history.md ~/.claude/skills/book-finder/
```

### Option 2: Direct Download

```bash
mkdir -p ~/.claude/skills/book-finder
cd ~/.claude/skills/book-finder

# Download skill files
curl -O https://raw.githubusercontent.com/aupsy/childrens-book-finder/main/SKILL.md
curl -O https://raw.githubusercontent.com/aupsy/childrens-book-finder/main/book-finder-history.md
```

### Option 3: Symlink (For Development)

```bash
# Clone the repository
git clone https://github.com/aupsy/childrens-book-finder.git ~/projects/childrens-book-finder

# Create symlink
ln -s ~/projects/childrens-book-finder ~/.claude/skills/book-finder
```

This way you can pull updates with `git pull` and they'll be immediately available.

---

## Customization

### Change Library System

Edit `~/.claude/skills/book-finder/SKILL.md`:

1. Find: `Surrey Public Library`
   Replace with: Your library name

2. Find: `https://surrey.bibliocommons.com/`
   Replace with: Your library's catalog URL

3. Find: `Semiahmoo`
   Replace with: Your preferred branch name

### Change Age Range

Edit `SKILL.md`:

1. Find: `5-year-olds` or `5-year-old`
   Replace with: Your target age (e.g., `3-year-olds`, `7-year-olds`)

2. Update the description in the YAML frontmatter to match

### Create Multiple Age-Specific Skills

```bash
# Create separate skills for different ages
cp -r ~/.claude/skills/book-finder ~/.claude/skills/book-finder-age3
cp -r ~/.claude/skills/book-finder ~/.claude/skills/book-finder-age7

# Edit each SKILL.md to customize age range
# Each will have its own independent history!
```

---

## Troubleshooting

### "Chrome integration not available"

**Problem**: Chrome automation isn't working

**Solutions**:
- Make sure you started Claude with `claude --chrome`
- Verify the Chrome extension is installed and enabled (check `chrome://extensions/`)
- Check that Chrome is running
- Try restarting both Claude Code and Chrome

### "Not logged into library"

**Problem**: Can't place holds automatically

**Solutions**:
- Open Chrome and manually log in to your library's website
- Make sure you're logged in BEFORE running the skill
- Check that you're using the same Chrome profile where you logged in
- The automation uses your existing session - keep Chrome open

### "Failed to place hold"

**Problem**: Hold placement failed

**Solutions**:
- Check that the book is actually available in the catalog
- Verify you have no outstanding fees or blocks on your account
- Ensure you're not at the maximum hold limit (usually 15 items)
- Try placing the hold manually to see if there's an account issue
- Check if your library card is expired

### "Skill not found"

**Problem**: `/book-finder` command doesn't work

**Solutions**:
- Skills in `~/.claude/skills/` are auto-discovered, no registration needed
- Try restarting Claude Code to force skill discovery
- Check that `SKILL.md` exists at `~/.claude/skills/book-finder/SKILL.md`
- Verify the YAML frontmatter has `name: book-finder`

### Claude Plan Requirements

**Chrome automation requires a paid Claude plan** (Pro, Team, or Enterprise). The free plan does not support browser automation.

**Without a paid plan**: The skill still works! You'll get:
- Book recommendations with ratings and reviews
- Library availability checks
- Direct links to manually place holds

### History File Issues

**Problem**: Seeing duplicate books

**Solution**: Check that history file exists and is being written to:
```bash
cat ~/.claude/skills/book-finder/book-finder-history.md
```

If it's empty or missing, the skill will create it automatically on the next run.

**To reset history**: Simply delete the file:
```bash
rm ~/.claude/skills/book-finder/book-finder-history.md
```

---

## Security & Privacy

### What's Safe ✅

- **Uses your existing Chrome session** - No credentials stored
- **All local** - History stored only on your machine
- **Visible actions** - You can see everything the automation does
- **Cancellable** - You can stop automation at any time
- **Read-only** - Doesn't modify your account settings

### What It Never Does ❌

- Store your library card number or PIN
- Transmit credentials anywhere
- Modify your library account settings
- Access pages outside your library's catalog
- Send data to external servers

### Data Storage

All data is stored locally:
- **History file**: `~/.claude/skills/book-finder/book-finder-history.md`
- **No cloud sync** - Stays on your machine
- **Delete anytime** - Just remove the history file

---

## Performance Tips

### Speed Up Book Discovery

The skill searches multiple sources (Goodreads, award lists, etc.). To make it faster:

1. Use specific queries: "Find Caldecott winners for 5-year-olds"
2. Let history build up - the skill gets faster as it learns what you've seen

### Optimize Library Searches

If your library is slow:

1. Search fewer books at once
2. Use the manual links instead of automation
3. Check library status before asking Claude (saves API calls)

---

## Advanced Configuration

### Custom Search Sources

Want to add more book sources? Edit `SKILL.md` and add to the search instructions:

```markdown
- **WebSearch**: Search for "Newbery Medal picture books age 5"
- **WebFetch**: Fetch from specific lists at https://your-favorite-book-site.com
```

### Multiple Library Systems

Want to check multiple libraries? Create separate skills:

```bash
cp -r ~/.claude/skills/book-finder ~/.claude/skills/book-finder-surrey
cp -r ~/.claude/skills/book-finder ~/.claude/skills/book-finder-vancouver

# Edit each to point to different library systems
```

---

## Getting Help

### Resources

- **GitHub Issues**: [Report bugs](https://github.com/aupsy/childrens-book-finder/issues)
- **Discussions**: [Ask questions](https://github.com/aupsy/childrens-book-finder/discussions)
- **Claude Code Docs**: https://code.claude.com/docs
- **Chrome Integration**: https://code.claude.com/docs/en/chrome.md

### Common Questions

**Q: Can I use this with other library systems?**
A: Yes! Works with any BiblioCommons library and most online catalogs. Just update the URLs in SKILL.md.

**Q: Does this work for other ages?**
A: Absolutely! Just change `5-year-olds` to any age in SKILL.md.

**Q: Can I share my history with family?**
A: Yes, the history file can be shared. Just copy `book-finder-history.md` between machines.

**Q: Will this work outside the US/Canada?**
A: Yes, as long as your library has an online catalog with searchable URLs.

---

## Next Steps

Once installed:

1. ✅ Test the basic skill (without Chrome)
2. ✅ Enable Chrome automation (optional)
3. ✅ Customize for your library (if not Surrey)
4. ✅ Try finding books!
5. ✅ Star the repo if you find it useful! ⭐

Happy book hunting! 📚✨
