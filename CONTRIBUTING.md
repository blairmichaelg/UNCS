# Contributing to UNCS

First off, thank you for considering contributing to UNCS! 🎉 It's people like you that make UNCS such a great tool for guitar learners around the world.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Your First Code Contribution](#your-first-code-contribution)
  - [Pull Requests](#pull-requests)
- [Style Guidelines](#style-guidelines)
  - [Git Commit Messages](#git-commit-messages)
  - [JavaScript Style Guide](#javascript-style-guide)
  - [Documentation Style Guide](#documentation-style-guide)
- [Development Setup](#development-setup)
- [Testing](#testing)

## Code of Conduct

This project and everyone participating in it is governed by the [UNCS Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the [existing issues](https://github.com/blairmichaelg/UNCS/issues) as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible using our [bug report template](.github/ISSUE_TEMPLATE/bug_report.md).

**Guidelines for bug reports:**
- Use a clear and descriptive title
- Describe the exact steps to reproduce the problem
- Provide specific examples to demonstrate the steps
- Describe the behavior you observed and what you expected to see
- Include screenshots if relevant
- Include your environment details (OS, browser, Node version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please use our [feature request template](.github/ISSUE_TEMPLATE/feature_request.md) and include:

- A clear and descriptive title
- A detailed description of the proposed functionality
- Explain why this enhancement would be useful
- List any alternative solutions you've considered

### Your First Code Contribution

Unsure where to begin? You can start by looking through these issues:
- `good-first-issue` - issues that should only require a few lines of code
- `help-wanted` - issues that may be more involved

### Pull Requests

The process described here has several goals:
- Maintain UNCS's quality
- Fix problems that are important to users
- Enable a sustainable system for maintainers to review contributions

**Please follow these steps:**

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our style guidelines
3. **Test your changes** - ensure all tests pass
4. **Update documentation** if you changed any functionality
5. **Ensure the test suite passes** by running `npm test`
6. **Ensure your code lints** by running `npm run lint`
7. **Submit a pull request**

#### Pull Request Guidelines

- Fill in the required template
- Follow the [JavaScript style guide](#javascript-style-guide)
- Include appropriate test coverage
- Update documentation for any changed functionality
- End all files with a newline
- Keep pull requests focused - one feature or bug fix per PR

## Style Guidelines

### Git Commit Messages

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line
- Consider starting the commit message with an applicable emoji:
  - 🎨 `:art:` - Improving structure/format of code
  - ⚡ `:zap:` - Improving performance
  - 🐛 `:bug:` - Fixing a bug
  - ✨ `:sparkles:` - Adding a new feature
  - 📝 `:memo:` - Writing docs
  - ✅ `:white_check_mark:` - Adding tests
  - 🔒 `:lock:` - Fixing security issues
  - ⬆️ `:arrow_up:` - Upgrading dependencies
  - ♻️ `:recycle:` - Refactoring code

**Example:**
```
✨ Add chord progression builder feature

- Implement chord selection interface
- Add progression playback functionality
- Create tests for progression builder

Closes #123
```

### JavaScript Style Guide

All JavaScript code must adhere to the following standards:

#### General Principles
- Use **camelCase** for variable and function names
- Use **PascalCase** for class names
- Use **UPPER_SNAKE_CASE** for constants
- Prefer `const` over `let`, avoid `var`
- Use strict equality (`===` and `!==`)
- Maximum line length: 100 characters
- Use 2 spaces for indentation (no tabs)

#### Code Examples

```javascript
// Good
const userName = 'John';
const MAX_RETRY_ATTEMPTS = 3;

class ChordLibrary {
  constructor() {
    this.chords = [];
  }

  addChord(chord) {
    this.chords.push(chord);
  }
}

// Bad
var user_name = 'John';  // Wrong: using var and snake_case
const max_retry_attempts = 3;  // Wrong: constants should be UPPER_SNAKE_CASE
```

#### Function Documentation (JSDoc)

```javascript
/**
 * Calculates the difficulty level of a chord based on finger positions
 * @param {Object} chord - The chord object
 * @param {string} chord.name - Name of the chord
 * @param {Array<number>} chord.frets - Fret positions for each string
 * @returns {number} Difficulty rating from 1-10
 * @throws {Error} If chord object is invalid
 * @example
 * const difficulty = calculateChordDifficulty({
 *   name: 'Fmaj7',
 *   frets: [1, 3, 2, 2, 1, 0]
 * });
 */
function calculateChordDifficulty(chord) {
  // Implementation
}
```

#### Async/Await
Prefer async/await over raw promises for better readability:

```javascript
// Good
async function fetchUserProgress(userId) {
  try {
    const response = await fetch(`/api/users/${userId}/progress`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Failed to fetch user progress:', error);
    throw error;
  }
}

// Avoid
function fetchUserProgress(userId) {
  return fetch(`/api/users/${userId}/progress`)
    .then(response => response.json())
    .catch(error => {
      console.error('Failed to fetch user progress:', error);
      throw error;
    });
}
```

#### Error Handling
Always handle errors gracefully:

```javascript
// Good
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  logger.error('Operation failed:', error);
  return defaultValue;
}

// Bad
const result = await riskyOperation();  // Unhandled potential error
```

### Documentation Style Guide

- Use Markdown for all documentation
- Include code examples where appropriate
- Keep language clear and concise
- Use proper heading hierarchy
- Include a table of contents for long documents

## Development Setup

1. **Clone your fork:**
```bash
git clone https://github.com/YOUR_USERNAME/UNCS.git
cd UNCS
```

2. **Add upstream remote:**
```bash
git remote add upstream https://github.com/blairmichaelg/UNCS.git
```

3. **Install dependencies:**
```bash
npm install
```

4. **Create a feature branch:**
```bash
git checkout -b feature/your-feature-name
```

5. **Start development server:**
```bash
npm run dev
```

## Testing

We take testing seriously. Please ensure all tests pass before submitting a PR.

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run linting
npm run lint

# Auto-fix linting issues
npm run lint:fix
```

### Writing Tests

- Write tests for all new features
- Update tests when modifying existing features
- Aim for 80%+ code coverage
- Use descriptive test names

**Example Test:**
```javascript
describe('ChordLibrary', () => {
  describe('addChord', () => {
    it('should add a valid chord to the library', () => {
      const library = new ChordLibrary();
      const chord = { name: 'C', frets: [0, 3, 2, 0, 1, 0] };
      
      library.addChord(chord);
      
      expect(library.chords).toHaveLength(1);
      expect(library.chords[0]).toEqual(chord);
    });

    it('should throw an error when adding an invalid chord', () => {
      const library = new ChordLibrary();
      const invalidChord = { name: 'C' };  // Missing frets
      
      expect(() => library.addChord(invalidChord)).toThrow();
    });
  });
});
```

## Additional Notes

### Issue and Pull Request Labels

| Label | Description |
|-------|-------------|
| `bug` | Something isn't working |
| `enhancement` | New feature or request |
| `documentation` | Improvements or additions to documentation |
| `good-first-issue` | Good for newcomers |
| `help-wanted` | Extra attention is needed |
| `question` | Further information is requested |
| `wontfix` | This will not be worked on |
| `duplicate` | This issue or PR already exists |

## Recognition

Contributors will be recognized in:
- The project README
- Release notes
- Our contributors page

Thank you for contributing to UNCS! 🎸

---

**Questions?** Feel free to open an issue or reach out to the maintainers.
