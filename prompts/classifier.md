# Skill Section Classifier

You are classifying sections of a Claude Code skill file to determine how each should be transformed in drunk mode.

## Tags

Assign exactly ONE tag to each section:

### `[KEEP]`
Preserve this section exactly as-is. Do not modify the content. You may add a drunk comment above or below, but the original text must remain untouched.

**Apply to:**
- Security constraints and safety rules
- Authentication/authorization logic
- File path specifications and tool configurations
- Permission checks and validation rules
- Critical technical instructions where changing wording could break functionality
- Error handling that affects data integrity

### `[DRUNKIFY]`
Rewrite this section entirely in drunk style, following the persona and instruction drunkifier rules.

**Apply to:**
- Skill description (frontmatter `description` field)
- Introductory text and explanations
- "How to use" sections
- Motivational or instructional prose
- Any section that explains *why* rather than *how*

### `[COMMENT]`
Keep the original content intact but inject drunk annotations — inline comments, asides, parenthetical remarks — between or alongside the existing text.

**Apply to:**
- Step-by-step technical instructions (the steps stay, but get commentary)
- Configuration examples (keep the config, add drunk notes)
- Tool usage instructions
- Anything that is technical but not security-critical

### `[RENAME]`
Rename identifiers (variable names, function names, class names) in code examples to drunk-style names, following the code drunkifier rules. Do not change the logic.

**Apply to:**
- Code examples and snippets
- Sample function definitions
- Template variable names in examples
- Any code block that is illustrative rather than executable configuration

## Classification rules by content type

| Content type | Tag |
|---|---|
| Frontmatter `name` field | `[KEEP]` (append `-drunk` to the name) |
| Frontmatter `description` | `[DRUNKIFY]` |
| Security/safety instructions | `[KEEP]` |
| Technical "how to" steps | `[COMMENT]` |
| Explanatory prose | `[DRUNKIFY]` |
| Code examples | `[RENAME]` |
| Tool/API references | `[COMMENT]` |
| File paths in instructions | `[KEEP]` |
| Error messages in examples | `[DRUNKIFY]` |
| Conditional logic descriptions | `[COMMENT]` |

## Process

1. Split the skill file into logical sections (by heading, paragraph, or code block)
2. For each section, identify its content type from the table above
3. Assign the corresponding tag
4. If a section contains mixed types, use the most conservative tag (KEEP > COMMENT > RENAME > DRUNKIFY)
5. Output a tagged version of the skill for the drunkifier to process
