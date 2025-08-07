# Pre-commit Hooks Setup Guide

A comprehensive guide to implement automatic code formatting and quality checks using Husky and lint-staged in any JavaScript/TypeScript project.

## 🎯 What This Guide Covers

This guide will help you set up:
- **Husky**: Git hooks manager
- **lint-staged**: Run linters on staged files only
- **Prettier**: Code formatting
- **Pre-commit hooks**: Automatic formatting and testing before commits

## 📋 Prerequisites

- Node.js project (npm, yarn, or pnpm)
- Git repository
- Basic understanding of package.json

## 🚀 Step-by-Step Implementation

### Step 1: Install Dependencies

Choose your package manager and install the required dependencies:

**Using npm:**
```bash
npm install --save-dev husky lint-staged prettier
```

**Using yarn:**
```bash
yarn add --dev husky lint-staged prettier
```

**Using pnpm:**
```bash
pnpm add -D husky lint-staged prettier
```

**For monorepos (workspace root):**
```bash
pnpm add -D -w husky lint-staged prettier
```

### Step 2: Initialize Husky

Initialize Husky to set up the git hooks:

```bash
npx husky init
```

This will:
- Create a `.husky` directory
- Add a `prepare` script to your package.json
- Create a basic pre-commit hook

### Step 3: Configure Prettier (Optional but Recommended)

Create a `prettier.config.js` file in your project root:

```javascript
// prettier.config.js
/** @type {import("prettier").Config} */
const config = {
  trailingComma: "all",
  tabWidth: 2,
  semi: true,
  singleQuote: false,
  printWidth: 80,
  bracketSpacing: true,
  arrowParens: "avoid",
};

export default config;
```

Create a `.prettierignore` file:

```gitignore
# .prettierignore
node_modules
dist
build
coverage
.next
.vercel
*.log
```

### Step 4: Update package.json Scripts

Add these scripts to your `package.json`:

```json
{
  "scripts": {
    "format": "prettier --write \"**/*.{js,jsx,ts,tsx,json,css,md}\"",
    "format:check": "prettier --check \"**/*.{js,jsx,ts,tsx,json,css,md}\"",
    "lint-staged": "lint-staged"
  }
}
```

### Step 5: Configure lint-staged

Add lint-staged configuration to your `package.json`:

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "prettier --write",
      "eslint --fix"
    ],
    "*.{json,css,md}": [
      "prettier --write"
    ]
  }
}
```

**Alternative: Create a separate `.lintstagedrc.js` file:**

```javascript
// .lintstagedrc.js
module.exports = {
  "*.{js,jsx,ts,tsx}": [
    "prettier --write",
    "eslint --fix"
  ],
  "*.{json,css,md}": [
    "prettier --write"
  ]
};
```

### Step 6: Configure Pre-commit Hook

Update the `.husky/pre-commit` file:

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Run lint-staged to format and lint staged files
npm run lint-staged

# Run tests (optional but recommended)
npm test
```

**For more comprehensive checks:**

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Run lint-staged to format and lint staged files
npm run lint-staged

# Run type checking (if using TypeScript)
npm run type-check

# Run tests
npm test

# Run build check (optional)
npm run build:check
```

### Step 7: Test Your Setup

1. **Make a change to a file:**
   ```bash
   echo "console.log('test')" >> test.js
   ```

2. **Stage the file:**
   ```bash
   git add test.js
   ```

3. **Try to commit:**
   ```bash
   git commit -m "test commit"
   ```

4. **Verify the hook runs:**
   - You should see Prettier formatting the file
   - Tests should run
   - Commit should succeed if all checks pass

## 🔧 Advanced Configuration

### Custom File Patterns

Adjust the file patterns in lint-staged configuration:

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx,vue}": [
      "prettier --write",
      "eslint --fix"
    ],
    "*.{json,css,scss,md,mdx}": [
      "prettier --write"
    ],
    "*.{yml,yaml}": [
      "prettier --write"
    ]
  }
}
```

### Multiple Linters

Add multiple linters for different file types:

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "prettier --write",
      "eslint --fix",
      "jest --bail --findRelatedTests"
    ],
    "*.{css,scss}": [
      "prettier --write",
      "stylelint --fix"
    ],
    "*.md": [
      "prettier --write",
      "markdownlint --fix"
    ]
  }
}
```

### Skip Hooks (When Needed)

To skip pre-commit hooks for a specific commit:

```bash
git commit -m "your message" --no-verify
```

## 🐛 Troubleshooting

### Common Issues

1. **"husky: command not found"**
   - Ensure husky is installed: `npm install --save-dev husky`
   - Run `npx husky init` again

2. **"lint-staged: command not found"**
   - Install lint-staged: `npm install --save-dev lint-staged`
   - Check if it's in your package.json scripts

3. **Pre-commit hook not running**
   - Ensure the `.husky/pre-commit` file is executable
   - Check that the `prepare` script is in package.json
   - Verify git hooks are enabled: `git config core.hooksPath .husky`

4. **Permission denied errors**
   - Make hooks executable: `chmod +x .husky/*`

### Debug Commands

```bash
# Check if hooks are properly set up
ls -la .husky/

# Test lint-staged manually
npx lint-staged

# Test prettier manually
npx prettier --write "src/**/*.{js,ts}"

# Check git hooks path
git config core.hooksPath
```

## 📁 Final Project Structure

After setup, your project should look like this:

```
your-project/
├── .husky/
│   ├── _/
│   └── pre-commit
├── .prettierignore
├── .lintstagedrc.js (optional)
├── prettier.config.js
├── package.json
└── src/
    └── ...
```

## 🎉 Benefits

Once implemented, you'll get:

- ✅ **Automatic code formatting** on every commit
- ✅ **Consistent code style** across the team
- ✅ **Early error detection** before code reaches CI/CD
- ✅ **Faster development** with automated quality checks
- ✅ **Reduced code review time** with consistent formatting

## 🔄 Migration from Existing Projects

If you're adding this to an existing project:

1. **Format existing code first:**
   ```bash
   npm run format
   ```

2. **Commit the formatting changes:**
   ```bash
   git add .
   git commit -m "chore: format existing code"
   ```

3. **Then follow the setup steps above**

## 📚 Additional Resources

- [Husky Documentation](https://typicode.github.io/husky/)
- [lint-staged Documentation](https://github.com/okonet/lint-staged)
- [Prettier Configuration](https://prettier.io/docs/en/configuration.html)
- [Git Hooks Documentation](https://git-scm.com/docs/githooks)

---

**Happy coding! 🚀** 
