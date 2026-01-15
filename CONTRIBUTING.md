# Contributing to Children's Book Finder

Thank you for your interest in contributing! This project welcomes contributions from everyone.

## How to Contribute

### Reporting Bugs

Found a bug? Please [open an issue](https://github.com/aupsy/childrens-book-finder/issues) with:

- **Clear title** describing the problem
- **Steps to reproduce** the issue
- **Expected behavior** vs actual behavior
- **Environment details** (OS, Claude Code version, Chrome version)
- **Screenshots** if applicable

### Suggesting Features

Have an idea? [Open an issue](https://github.com/aupsy/childrens-book-finder/issues) with:

- **Clear description** of the feature
- **Use case** - why would this be useful?
- **Examples** of how it would work
- **Alternatives** you've considered

### Pull Requests

Ready to code? Here's how:

1. **Fork the repository**
   ```bash
   # Click "Fork" on GitHub, then:
   git clone https://github.com/YOUR-USERNAME/childrens-book-finder.git
   cd childrens-book-finder
   ```

2. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/bug-description
   ```

3. **Make your changes**
   - Follow the existing code style
   - Test your changes thoroughly
   - Update documentation if needed

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add feature: description of what you did"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Open a Pull Request**
   - Go to the [original repository](https://github.com/aupsy/childrens-book-finder)
   - Click "New Pull Request"
   - Select your fork and branch
   - Fill out the PR template

## Development Guidelines

### Code Style

- Use clear, descriptive variable names
- Add comments for complex logic
- Keep functions focused and single-purpose
- Follow the existing markdown formatting

### Testing

Before submitting a PR, test:

1. **Basic functionality** - Does the skill find books?
2. **History tracking** - Are duplicates avoided?
3. **Library integration** - Do catalog searches work?
4. **Edge cases** - What if no books are found?

### Documentation

Update documentation if you:

- Add new features
- Change existing behavior
- Add configuration options
- Fix bugs that affect usage

## Ideas for Contributions

Not sure where to start? Here are some ideas:

### 🎨 Enhancements

- **More library systems**: Add support for Koha, Sierra, etc.
- **Genre filters**: Let users specify genres (STEM, diversity, etc.)
- **Reading level**: Add Lexile/Guided Reading level info
- **Series detection**: Group books by series
- **Audio/eBook preference**: Prefer digital formats

### 🌍 Localization

- **Multi-language support**: Support for non-English books
- **International libraries**: Templates for libraries outside North America
- **Translation**: Translate README and docs to other languages

### 🔧 Technical Improvements

- **Better error handling**: More informative error messages
- **Retry logic**: Handle temporary network failures
- **Caching**: Cache book searches to speed up repeated queries
- **Rate limiting**: Respect API rate limits gracefully

### 📚 Content

- **Age-specific skills**: Pre-configured skills for different ages
- **Book lists**: Curated lists (award winners, diverse authors, etc.)
- **Review aggregation**: Pull from multiple review sources
- **Video tutorials**: Show how to set up and use the skill

### 🐛 Bug Fixes

- Check [open issues](https://github.com/aupsy/childrens-book-finder/issues) labeled `bug`
- Test edge cases and fix issues you find
- Improve error messages and handling

## Questions?

- **General questions**: [GitHub Discussions](https://github.com/aupsy/childrens-book-finder/discussions)
- **Bug reports**: [GitHub Issues](https://github.com/aupsy/childrens-book-finder/issues)
- **Feature requests**: [GitHub Issues](https://github.com/aupsy/childrens-book-finder/issues)

## Code of Conduct

Be respectful and constructive:

- Use welcoming and inclusive language
- Respect differing viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards other community members

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for helping make this project better! 🎉📚
