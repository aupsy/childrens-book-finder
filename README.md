# Children's Book Finder - Claude Code Skill

A custom Claude Code skill that helps find excellent books for 5-year-olds, tracks reading history to avoid duplicates, and automatically places holds at your local library.

**Currently configured for**: Surrey Public Library (Semiahmoo branch) - but can be customized for any library!

## ✨ Features

- 🔍 **Smart Book Discovery** - Finds top-rated, age-appropriate books from Goodreads, award lists, and parent reviews
- 📚 **History Tracking** - Never shows the same book twice across sessions
- 🏛️ **Library Integration** - Checks availability at your library in real-time
- 🤖 **Automated Holds** - Automatically places library holds using Chrome automation (optional)
- 📝 **Session Recording** - Tracks all searches, selections, and holds placed

## 📋 What This Skill Does

1. Reads your history to see what books you've already been shown
2. Searches for 10 highly-rated books appropriate for 5-year-olds
3. Presents books with ratings, summaries, and parent reviews
4. Checks your local library for availability
5. Places holds automatically (with Chrome) or provides manual links
6. Saves the session so you get fresh recommendations next time

## 🚀 Installation

### Step 1: Install the Skill

1. Copy the skill files to your Claude Code skills directory:

```bash
# Clone this repository
git clone https://github.com/aupsy/childrens-book-finder.git

# Copy to Claude Code skills directory
mkdir -p ~/.claude/skills/book-finder
cp childrens-book-finder/SKILL.md ~/.claude/skills/book-finder/
cp childrens-book-finder/book-finder-history.md ~/.claude/skills/book-finder/
```

2. That's it! Claude Code automatically discovers skills in `~/.claude/skills/`

### Step 2: (Optional) Enable Chrome Automation

For automatic hold placement, you need Chrome integration:

1. Install [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude-in-chrome/bklegmhnjbjdnfhhfeoglaohajdjidef) (v1.0.36+)
2. Requires Claude Code v2.0.73+ and a paid Claude plan (Pro, Team, or Enterprise)
3. Start Claude Code with: `claude --chrome`
4. Log into your library in Chrome before using the skill

**Without Chrome**: The skill still works great! You'll get direct links to place holds manually.

## 📖 Usage

Simply ask Claude:

```
Find books for my 5-year-old
```

Or invoke directly:

```
/book-finder
```

The skill will:
1. Show you 10 new books (excluding any you've seen before)
2. Ask which ones you want
3. Check your library's availability
4. Place holds at your preferred branch

## 🎯 Example Session

```
You: Find books for my 5-year-old

Claude: I'll search for top-rated books...

📚 Top 10 Books for Your 5-Year-Old

1. **The Giving Tree** by Shel Silverstein
   ⭐ Rating: 4.39/5 (1,235,064 ratings)

   Summary: A moving story about a tree who loves a boy...

   What parents say: Teaches unconditional love and generosity...

[9 more books...]

Which books would you like to hold? (e.g., "1, 3, 5")

You: 1, 4, 7

Claude: Checking Surrey Public Library...

✅ The Giving Tree - Available (3 copies)
✅ Click Clack Moo - Available (5 copies)
❌ Book 7 - Not in collection

[If Chrome enabled]: Placing holds automatically...
✓ Hold placed for The Giving Tree at Semiahmoo Branch!
✓ Hold placed for Click Clack Moo at Semiahmoo Branch!

All done! You'll get notifications when they're ready.
```

## 🔧 Customization

Want to adapt this skill for your needs? Edit `SKILL.md`:

### Change the Age Range

Find and replace `5-year-olds` with your target age (e.g., `3-year-olds`, `7-year-olds`)

### Change the Library System

Replace:
- `Surrey Public Library` with your library name
- `https://surrey.bibliocommons.com/` with your library's catalog URL
- `Semiahmoo` with your preferred branch name

### Change Number of Books

Search for `10 NEW books` and change to your preferred number

### Multiple Ages

You can create multiple versions of this skill:
- `~/.claude/skills/book-finder-age3/`
- `~/.claude/skills/book-finder-age5/`
- `~/.claude/skills/book-finder-age7/`

Each with their own history file!

## 📁 Files

- **SKILL.md** - Main skill instructions for Claude (required)
- **README.md** - This file (for humans)
- **SETUP.md** - Detailed setup guide with troubleshooting
- **book-finder-history.md** - Template history file (auto-created)
- **LICENSE** - MIT License

## 🔐 Privacy & Security

- **No credentials stored** - Uses your existing Chrome session
- **No data sent anywhere** - All processing happens locally
- **History is local** - Stored only on your machine at `~/.claude/skills/book-finder/book-finder-history.md`
- **You control everything** - Delete history anytime to reset

## 📚 Supported Libraries

Currently configured for Surrey Public Library (British Columbia, Canada), but works with any library using:
- **BiblioCommons** catalog system (most North American libraries)
- Any online catalog with searchable URLs

Popular BiblioCommons libraries:
- New York Public Library
- Toronto Public Library
- Seattle Public Library
- Chicago Public Library
- And 100+ more!

## 🤝 Contributing

Found a bug? Want to add features? Contributions welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

Ideas for contributions:
- Support for more library systems (Koha, Sierra, etc.)
- Multi-language support
- Different age ranges as separate skills
- Genre-specific searches (STEM books, diversity, etc.)

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built for [Claude Code](https://claude.ai/code) by Anthropic
- Book data from Goodreads, library catalogs, and award lists
- Inspired by parents looking for great books for their kids!

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/aupsy/childrens-book-finder/issues)
- **Discussions**: [GitHub Discussions](https://github.com/aupsy/childrens-book-finder/discussions)
- **Claude Code Docs**: https://code.claude.com/docs

## 🎉 Happy Reading!

We hope this skill helps you discover amazing books for your child. Every session brings 10 new recommendations - never running out of great reads! 📚✨
