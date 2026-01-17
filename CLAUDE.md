# CLAUDE.md - AI Assistant Guide for awesome-automator

This document provides comprehensive guidance for AI assistants working with the awesome-automator repository.

## Repository Overview

**Repository Name:** awesome-automator
**Type:** Documentation-only curated list
**Purpose:** A curated collection of macOS automator workflows and related resources
**Last Active Development:** May 2019
**Current State:** Maintenance mode (reference repository)

### Key Characteristics
- **Zero application code** - This is purely a documentation repository
- **No dependencies** - No package managers, no external dependencies
- **No build system** - No compilation, bundling, or deployment required
- **No testing infrastructure** - No test frameworks or test files
- **No CI/CD pipelines** - No automated workflows or deployment processes

## Repository Structure

```
awesome-automator/
├── .git/                    # Git metadata
├── README.adoc              # Main documentation file (18 lines)
└── CLAUDE.md                # This file - AI assistant guide
```

### File Inventory
1. **README.adoc** - The sole content file, containing categorized links to macOS automator workflows and tools
2. **CLAUDE.md** - This guide for AI assistants

## Documentation Format

### AsciiDoc (README.adoc)
The repository uses **AsciiDoc** format for its main documentation.

**Key AsciiDoc Syntax:**
```asciidoc
# Top-level heading (document title)
## Second-level heading (sections)

- Bullet list item
- Another item with link - https://example.com
```

**Important Notes:**
- AsciiDoc uses `#` for the document title (level 0)
- `##` creates level 1 headings (sections)
- Links can be inline: `https://example.com` or with text: `https://example.com[Link Text]`
- Single hyphens `-` create unordered lists

## Content Organization

The README.adoc follows this structure:

1. **Document Title:** Project name
2. **Brief Description:** One-line purpose statement
3. **Categorized Sections:** Organized by use case
   - Collections
   - Development
   - Lookup
   - Translate
   - GitHub Search by Tag
4. **External References:** All content links to external GitHub repositories

### Current Categories

| Category | Purpose | Example Resources |
|----------|---------|-------------------|
| Collections | Curated collections of workflows | sparanoid/automator-workflows |
| Development | Developer tools integration | VSCode folder opener |
| Lookup | Information lookup services | Crypto address quick look |
| Translate | Translation services | macOS translation services |
| GitHub Search | Discovery resources | Topic-based GitHub search |

## Development Workflow

### Git Branch Strategy

**Primary Branch:** `main` (or master)
**Feature Branches:** `claude/*` prefix with session ID suffix
**Current Working Branch:** `claude/add-claude-documentation-h0Djx`

### Making Changes

1. **Develop on designated branch:**
   ```bash
   git checkout claude/add-claude-documentation-h0Djx
   # or create if it doesn't exist:
   git checkout -b claude/add-claude-documentation-h0Djx
   ```

2. **Edit README.adoc** using appropriate tools:
   - Use `Read` tool to review current content
   - Use `Edit` tool for modifications (preserve AsciiDoc formatting)

3. **Commit changes:**
   ```bash
   git add README.adoc CLAUDE.md
   git commit -m "Brief description of changes"
   ```

4. **Push to remote:**
   ```bash
   git push -u origin claude/add-claude-documentation-h0Djx
   ```
   - CRITICAL: Branch must start with `claude/` and match session ID
   - Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) if network errors occur

### Commit Message Conventions

Based on git history, this repository uses simple, descriptive commit messages:
- "Update README.adoc" - for content updates
- "Add [Section Name] section" - for new sections
- "Fix [issue description]" - for corrections

**Best Practices:**
- Keep messages concise (1 line preferred)
- Use imperative mood ("Add" not "Added")
- Reference the affected file when not obvious

## Content Guidelines

### Adding New Resources

When adding macOS automator workflows or related tools:

1. **Verify relevance:** Ensure the resource is related to macOS Automator workflows
2. **Check category fit:** Place in existing category or create new one if needed
3. **Link format:**
   ```asciidoc
   - Resource Name - https://github.com/user/repo
   ```
4. **Quality criteria:**
   - Prefer GitHub-hosted resources
   - Verify links are active
   - Prioritize well-maintained projects

### Creating New Sections

If adding a new category:

1. **Follow existing pattern:**
   ```asciidoc
   ## New Category Name
   - First Resource - https://github.com/user/repo
   ```

2. **Maintain logical order:** Group related sections together
3. **Keep alphabetical or by importance** within sections

### Editing Existing Content

**DO:**
- Fix broken links
- Update resource descriptions
- Add new relevant resources
- Improve formatting consistency

**DON'T:**
- Remove resources without verification (may still be valuable)
- Change the AsciiDoc format to Markdown or other formats
- Add unrelated content (keep focus on macOS Automator workflows)
- Add excessive detail (this is a curated list, not a tutorial)

## Common Tasks for AI Assistants

### Task 1: Add a New Resource

```bash
# 1. Read current README
Read: /home/user/awesome-automator/README.adoc

# 2. Edit to add resource in appropriate section
Edit: Add line in relevant section with format:
"- Resource Name - https://github.com/user/repo"

# 3. Commit
git add README.adoc
git commit -m "Add [Resource Name] to [Category]"
git push -u origin <branch-name>
```

### Task 2: Fix Broken Links

```bash
# 1. Verify which links are broken (if requested by user)
# 2. Read README
# 3. Update broken link using Edit tool
# 4. Commit with message: "Fix broken link in [Section]"
```

### Task 3: Reorganize Sections

```bash
# 1. Read current README
# 2. Use Edit tool to restructure sections
# 3. Ensure AsciiDoc formatting remains valid
# 4. Commit with message: "Reorganize sections for clarity"
```

### Task 4: Update Documentation

```bash
# For CLAUDE.md updates:
# 1. Read current CLAUDE.md
# 2. Make necessary updates
# 3. Commit: "Update CLAUDE.md with [description]"
```

## Technical Considerations

### No Build Required
- Changes to README.adoc take effect immediately
- No compilation, bundling, or deployment steps
- No need to run tests (none exist)

### No Dependencies to Manage
- No `package.json`, `requirements.txt`, etc.
- No dependency updates needed
- No security vulnerability scanning required

### No Code Quality Tools
- No linters (not needed for documentation)
- No formatters configured
- Manual review of AsciiDoc syntax

### Git Configuration
- Repository uses standard Git configuration
- Remote URL uses local proxy: `http://local_proxy@127.0.0.1:46614/git/yordyi/awesome-automator`
- No Git hooks configured
- No pre-commit checks

## Common Pitfalls to Avoid

### 1. Format Confusion
❌ **Wrong:** Converting README.adoc to README.md
✅ **Right:** Maintain AsciiDoc format

### 2. Over-Engineering
❌ **Wrong:** Adding CI/CD, testing, build systems
✅ **Right:** Keep it simple - this is a documentation repository

### 3. Scope Creep
❌ **Wrong:** Adding detailed tutorials, code samples, or implementations
✅ **Right:** Maintain focus on curated links to external resources

### 4. Breaking Links
❌ **Wrong:** Removing or updating links without verification
✅ **Right:** Verify link validity before making changes

### 5. Git Branch Mistakes
❌ **Wrong:** Pushing to main/master directly
✅ **Right:** Use designated `claude/*` feature branch

## Quick Reference

### Essential Commands

```bash
# View current status
git status

# Check current branch
git branch --show-current

# Read main documentation
cat README.adoc

# Check git log
git log --oneline -5

# Fetch latest changes
git fetch origin <branch-name>
```

### File Paths
- Main documentation: `/home/user/awesome-automator/README.adoc`
- This guide: `/home/user/awesome-automator/CLAUDE.md`
- Git config: `/home/user/awesome-automator/.git/config`

### AsciiDoc Heading Levels
```asciidoc
# Document Title (Level 0)
## Section Heading (Level 1)
### Subsection (Level 2)
#### Sub-subsection (Level 3)
```

## Questions to Ask Users

When unsure about changes, ask users:

1. **New resource additions:**
   - "Should this resource go in [Category] or would you like a new section?"
   - "I found this resource is archived/unmaintained - should we still add it?"

2. **Structural changes:**
   - "Would you like me to reorganize sections alphabetically or by popularity?"
   - "Should we merge [Category A] and [Category B] since they're related?"

3. **Content updates:**
   - "This link appears broken - should I remove it or try to find the updated URL?"
   - "Should we add descriptions to each link or keep the current minimal format?"

## Project History Context

- **Created:** May 7, 2019
- **Initial Purpose:** Collect and curate macOS Automator workflow resources
- **Activity Level:** Low (last updated May 2019)
- **Current Status:** Reference repository in maintenance mode

**Commit Timeline:**
1. Initial README.md with basic structure
2. Added Development section (VSCode integration)
3. Added Collections section
4. Added GitHub search reference
5. Converted from Markdown to AsciiDoc
6. Added Lookup and Translate sections
7. Fixed heading formatting

## Future Considerations

While making changes, consider:

1. **Link rot:** GitHub repositories may become archived or deleted
2. **Technology evolution:** Some workflows may be obsolete with newer macOS versions
3. **Discovery:** GitHub's search and topic features have improved since 2019
4. **Maintenance:** Repository may benefit from periodic link validation

## Summary for AI Assistants

**Key Takeaways:**
- This is a **documentation-only** repository with zero code
- Uses **AsciiDoc format** (not Markdown)
- Contains **curated links** to external macOS Automator resources
- **No build, test, or deployment** processes required
- Follow **simple git workflow**: develop on `claude/*` branch, commit, push
- **Preserve formatting** and keep changes focused on link curation
- **Ask before major changes** to structure or organization

**When working on this repository:**
1. ✅ Read README.adoc first
2. ✅ Maintain AsciiDoc formatting
3. ✅ Keep changes simple and focused
4. ✅ Verify links before adding
5. ✅ Commit with clear messages
6. ✅ Push to correct branch (`claude/*` prefix)
7. ❌ Don't add code, build systems, or CI/CD
8. ❌ Don't convert to other formats
9. ❌ Don't over-engineer solutions

---

**Document Version:** 1.0
**Last Updated:** 2026-01-17
**Maintained By:** AI Assistants working with this repository
