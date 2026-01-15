# lint

## Overview
The Lint script is a C program that performs comprehensive code quality checks across project files and directories. It validates code formatting, style consistency, and language-specific syntax rules for multiple file types. The program is designed to catch common issues like whitespace problems, indentation inconsistencies, and language-specific style violations.

The linter recursively processes directories, automatically excluding common build artifacts and binary files, and provides detailed reports of issues including file paths and line numbers.

## Usage
```bash
lint [options]
```

## Options
* `-p [path]`: Specify a file or directory path to lint
* `-i [ignore_options]`: Comma-separated list of checks to ignore
* `-d [directories]`: Comma-separated list of additional directories to blacklist
* `-s`: Read file paths from stdin instead of using `-p`

## Ignore Options
The following checks can be disabled using the `-i` flag:

* `consecutive_spaces`: Ignore multiple consecutive spaces in lines
* `trailing_whitespace`: Ignore whitespace at the end of lines
* `empty_lines`: Ignore multiple consecutive empty lines

**Example:**
```bash
lint -p src/ -i "trailing_whitespace,empty_lines"
```

## Blacklisted Content

### Default Blacklisted Directories
The following directories are automatically excluded from linting:
* `node_modules`
* `build`
* `out`
* `vendor`
* `.git`

Additional directories can be excluded using the `-d` flag.

### Blacklisted File Extensions
Binary and media files are automatically excluded:
* Images: `.png`, `.jpeg`, `.jpg`, `.webp`, `.gif`
* Video: `.mp4`
* Archives: `.jar`, `.gz`, `.zip`
* Fonts: `.ttf`, `.otf`
* Packages: `.pkg`

## Validation Rules

### General Checks (All Files)

1. **Mixed Indentation**
   - Detects lines that mix tabs and spaces for indentation
   - Tracks indentation character consistency throughout the file

2. **Empty Lines with Whitespace**
   - Flags empty lines that contain spaces or tabs

3. **Multiple Consecutive Empty Lines**
   - Reports when two or more empty lines appear in sequence
   - Can be disabled with `-i empty_lines`

4. **Trailing Whitespace**
   - Detects spaces or tabs at the end of lines
   - Can be disabled with `-i trailing_whitespace`

5. **Consecutive Spaces**
   - Flags instances of two or more consecutive spaces within lines
   - Can be disabled with `-i consecutive_spaces`

### BrightScript-Specific Checks (`.brs` files)

1. **Missing 'then' in 'if' Statements**
   - Ensures `if` statements include the `then` keyword
   - Example: `if condition` → Error (should be `if condition then`)

2. **Function Parameter Type Annotations**
   - Validates that function parameters include type declarations
   - Checks for ` as ` keyword in parameter lists
   - Example: `function test(param)` → Error (should be `function test(param as String)`)

3. **Function Return Type**
   - Ensures functions declare return types
   - Example: `function test()` → Error (should be `function test() as String`)

4. **Empty Line Before End Statements**
   - Detects unnecessary empty lines before closing statements
   - Applies to: `end if`, `end sub`, `end while`, `end for`, `end function`

### XML-Specific Checks (`.xml` files)

1. **Self-Closing Tag Spacing**
   - Ensures a space exists before `/>` in self-closing tags
   - Example: `<tag/>` → Error (should be `<tag />`)

2. **Equals Sign Spacing**
   - Validates that no spaces surround equals signs in attributes
   - Example: `attr = "value"` → Error (should be `attr="value"`)

## Output Format

Issues are reported in the following format:

```
---------------------------------
[file_path]:[line_number]
[line_content]
[issue_description], [additional_issues_on_same_line]
```

**Example:**
```
---------------------------------
src/main.brs:42
if condition
Missing 'then' in 'if' statement

---------------------------------
components/layout.xml:15
<Button id="submitBtn"/>
Closing tag should have a space before '/'
```

## Examples

**Lint a single file:**
```bash
lint -p src/main.brs
```

**Lint entire directory:**
```bash
lint -p src/
```

**Lint with custom blacklist:**
```bash
lint -p . -d "tmp,cache,logs"
```

**Lint from stdin (e.g., git changed files):**
```bash
git diff --name-only | lint -s
```

**Ignore specific checks:**
```bash
lint -p src/ -i "consecutive_spaces,trailing_whitespace"
```

**Lint only modified files:**
```bash
find . -name "*.brs" -mtime -1 | lint -s
```

## Behavior Notes

- **Line-by-Line Processing**: Each line is validated independently with cumulative context
- **Issue Grouping**: Multiple issues on the same line are reported together
- **State Tracking**: Maintains indentation consistency and empty line context throughout file processing
- **Recursive Directory Processing**: Automatically traverses subdirectories unless blacklisted
- **Cross-Platform Compatibility**: Uses POSIX-compliant system calls for file operations
- **Memory Efficient**: Processes files in streaming fashion without loading entire files into memory
- **Extension Detection**: Case-insensitive file extension matching for blacklist checks
- **Non-Destructive**: Read-only operation that never modifies source files