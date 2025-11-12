# Setup Instructions

Follow these steps to recreate this prototype on a new system.

## Prerequisites

### 1. Install Node.js 18+ LTS
- **Download**: https://nodejs.org/
- **Verify installation**:
  ```bash
  node --version  # Should show v18.x.x or higher
  npm --version   # Should show v9.x.x or higher
  ```

### 2. Install Git
- **Download**: https://git-scm.com/
- **Verify installation**:
  ```bash
  git --version
  ```

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd ontology-prototype
```

### Step 2: Install Dependencies

```bash
npm install
```

This will install:
- `commander` - CLI framework
- `yaml` - YAML file parsing
- `typescript` - TypeScript compiler
- `tsx` - Fast TypeScript execution
- `vitest` - Testing framework
- And all type definitions

### Step 3: Build the Project

```bash
npm run build
```

This compiles TypeScript files from `src/` to `dist/`.

### Step 4: Verify Installation

```bash
# Check ontology consistency
npm run cli -- check
```

**Expected output:**
```
Validating ontology hierarchy...
✓ Total tags: 18
✓ Roots: 6
  - Personnel
  - Frameworks
  - Environment
  - Governance
  - Knowledge
  - Data

✓ Ontology is consistent
```

### Step 5: Run Tests

```bash
npm test
```

All tests should pass.

## Quick Validation

Try these commands to verify everything works:

```bash
# List all tags
npm run cli -- list

# Validate a tag
npm run cli -- validate Personnel.Development.FrontEnd.Vue3

# Get tag info
npm run cli -- info Personnel

# Search for tags
npm run cli -- search Development
```

## Alternative: Use Init Script

For automated setup, use the provided init script:

```bash
# Make executable
chmod +x init.sh

# Run it
./init.sh
```

Or:
```bash
bash init.sh
```

## Troubleshooting

### Issue: "Cannot find module" errors

**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Issue: TypeScript compilation errors

**Solution:**
```bash
npm install --save-dev typescript@latest
npm run build
```

### Issue: CLI not working

**Solution:**
Use `npm run cli --` instead of direct execution:
```bash
npm run cli -- validate Personnel
```

### Issue: Tests failing

**Solution:**
```bash
npm run clean
npm run build
npm test
```

### Issue: Permission denied on init.sh

**Solution:**
```bash
chmod +x init.sh
./init.sh
```

Or use bash directly:
```bash
bash init.sh
```

## Development Workflow

### For Development (No Build Required)
```bash
# Use tsx for instant execution
npm run cli -- <command>
npm test  # Runs in watch mode
```

### For Production Build
```bash
npm run build
node dist/cli.js <command>
```

### For Clean Rebuild
```bash
npm run clean
npm run build
```

## Project Structure After Setup

```
ontology-prototype/
├── node_modules/          # Dependencies (gitignored)
├── dist/                  # Compiled JS (gitignored)
├── src/                   # TypeScript source
│   ├── ontology.ts
│   ├── types.ts
│   └── cli.ts
├── ontology/              # YAML files
│   ├── ontology.yaml
│   ├── deprecated.yaml
│   └── changelog.yaml
├── test/
│   └── ontology.test.ts
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

## System Requirements

### Minimum
- **RAM**: 2GB available
- **Disk**: 500MB for project + dependencies
- **OS**: Windows 10+, macOS 10.15+, or Linux (any recent distribution)

### Recommended
- **RAM**: 4GB+ available
- **Disk**: 1GB for comfortable development
- **OS**: Latest stable version

## Next Steps After Installation

1. **Review the ontology**:
   ```bash
   npm run cli -- list
   ```

2. **Understand the structure**:
   ```bash
   npm run cli -- info Personnel.Development.FrontEnd
   ```

3. **Read the documentation**:
   - `README.md` - Usage guide
   - `docs/Current-Tag-Model.md` - Design decisions
   - `docs/Tagging-System-Overview.md` - Concepts

4. **Try modifying the ontology**:
   - Edit `ontology/ontology.yaml`
   - Add new tags
   - Run `npm run cli -- check` to validate

5. **Run tests frequently**:
   ```bash
   npm test
   ```

## Common Commands Reference

```bash
# Installation
npm install                 # Install dependencies
npm run build              # Build TypeScript

# Development
npm run cli -- <command>   # Run CLI without building
npm test                   # Run tests in watch mode
npm run clean              # Remove build artifacts

# Validation
npm run cli -- check       # Validate ontology
npm run cli -- validate <tag>  # Validate specific tag
npm run cli -- list        # List all tags

# Production
npm run build              # Build for production
node dist/cli.js <command> # Run built version
```

## Additional Resources

- **Node.js Documentation**: https://nodejs.org/docs
- **TypeScript Handbook**: https://www.typescriptlang.org/docs
- **Vitest Documentation**: https://vitest.dev
- **YAML Specification**: https://yaml.org/spec

## Getting Help

If you encounter issues:

1. **Check the logs**: Most commands show detailed error messages
2. **Verify versions**: Ensure Node.js 18+ and npm 9+
3. **Clean install**: Try removing `node_modules` and reinstalling
4. **Check documentation**: Review `README.md` and docs folder
5. **Run diagnostics**:
   ```bash
   node --version
   npm --version
   npm run cli -- check
   npm test
   ```

## Platform-Specific Notes

### Windows
- Use PowerShell or Git Bash for best compatibility
- Path separators are handled automatically
- `init.sh` may require Git Bash or WSL

### macOS
- May need to install Xcode Command Line Tools:
  ```bash
  xcode-select --install
  ```

### Linux
- Should work out of the box on most distributions
- Ensure Node.js is from official sources, not distro repos (often outdated)

---

**Setup Version**: 2.0  
**Last Updated**: 2024-11-12  
**Tested On**: macOS 14, Windows 11, Ubuntu 22.04