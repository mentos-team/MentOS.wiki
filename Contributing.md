Guidelines for contributing to MentOS.

## Welcome

Thank you for considering contributing to MentOS! We welcome contributions from developers of all skill levels.

## Ways to Contribute

1. **Code contributions** - Features, bug fixes, improvements
2. **Documentation** - Wiki pages, code comments, tutorials
3. **Bug reports** - Find and report issues
4. **Testing** - Test new features and provide feedback
5. **Reviews** - Review pull requests from other contributors

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork:

   ```bash
   git clone https://github.com/YOUR_USERNAME/MentOS.git
   cd MentOS
   ```

3. **Create a branch** for your feature, **starting from `develop`** (not `main`):

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/my-feature
   ```

## Code Guidelines

### C Coding Standards

MentOS follows strict C coding guidelines (see `.github/copilot-instructions.md`):

#### Naming Conventions

```c
// Functions and variables: snake_case
int calculate_sum(int a, int b);
char *user_name = "root";

// Types and structs: CamelCase or snake_case_t
typedef struct TaskStruct {
    //...
} task_struct_t;

// Constants and macros: UPPER_CASE
#define MAX_TASKS 256
#define IS_ALIGNED(x) ((x) % 4 == 0)
```

#### Code Style

```c
// Always initialize variables
int count = 0;
char *buffer = NULL;

// Use const where applicable
void process_data(const char *data, size_t len);

// Check return values
int fd = open("/file", O_RDONLY);
if (fd < 0) {
    pr_err("Failed to open file: %d\n", errno);
    return -1;
}

// Clear error handling
if (error_condition) {
    cleanup_resources();
    return -EINVAL;
}
```

#### Comments and Documentation

```c
/**
 * @brief Calculate the sum of two integers
 *
 * @param a First integer
 * @param b Second integer
 * @return Sum of a and b
 */
int calculate_sum(int a, int b)
{
    return a + b;
}

// Single-line comments for brief explanations
int result = calculate_sum(5, 10);  // Add 5 and 10
```

### Formatting

Use consistent formatting:

- **Indentation**: 4 spaces (no tabs)
- **Braces**: K&R style

  ```c
  if (condition) {
      // code
  } else {
      // code
  }
  ```

- **Line length**: Prefer <100 characters
- **Whitespace**: Space after keywords, around operators

Tool: `clang-format`. **`.clang-format` in the repository root is the authoritative style
definition** — where this page and that file disagree, the file wins. Run it before committing;
`pre-commit` hooks are used to enforce formatting and linting.

There is also a `.clang-tidy` configuration in the repository root for static analysis.

## Git Workflow

### Conventional Commits

Use Conventional Commits format:

```text
<type>(scope): short summary

Detailed description (optional)
```

**Types**:

- `feature` - New features
- `fix` - Bug fixes
- `documentation` - Documentation only
- `style` - Code style, formatting
- `refactor` - Code changes (not adding features or fixing bugs)
- `performance` - Performance improvements
- `test` - Adding or correcting tests
- `build` - Build system or dependencies
- `ci` - CI configuration
- `chore` - Maintenance tasks
- `revert` - Reverting previous commits
- `security` - Security-related improvements
- `ux` - User experience or UI improvements

This list is mirrored from `.github/copilot-instructions.md`; check there if it has moved on.

**Examples**:

```bash
git commit -m "feature(scheduler): add CFS scheduler implementation"
git commit -m "fix(kernel): handle NULL pointer in sys_fork"
git commit -m "documentation(wiki): add scheduling algorithms page"
git commit -m "test(mem): add buddy allocator unit tests"
```

### Branching Strategy

The authoritative description is in `.github/copilot-instructions.md` in the source repository:

- `main` - the latest stable, released version. Only hotfixes and release merges land here
  directly.
- `develop` - the integration branch. **All new features and bug fixes are merged into
  `develop`**, not into `main`.
- `feature/<feature-name>` - branch off `develop`, merge back into `develop`
- `fix/<bug-name>` - bug fixes
- `docs/<topic>` - documentation

A release is cut by merging `develop` into `main`, tagging `main` with `v<version>`, and then
merging `main` back into `develop`.

The repository also prefers a **simple, linear history: use rebase over merge where possible**.

### Example Workflow

```bash
# Start from develop, not main
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/add-tmpfs

# Make changes
# ... edit files ...

# Commit incrementally
git add fs/tmpfs.c inc/fs/tmpfs.h
git commit -m "feature(fs): add tmpfs basic structure"

git add fs/tmpfs.c
git commit -m "feature(fs): implement tmpfs read/write"

# Keep history linear: rebase onto the latest develop before pushing
git fetch origin
git rebase origin/develop

# Push to your fork
git push origin feature/add-tmpfs

# Open the pull request against `develop`
```

## Pull Request Process

### Before Submitting

1. **Test your changes**:

   ```bash
   make clean
   make
   make qemu
   # Test manually
   make qemu-test
   # Run automated tests
   ```

2. **Build documentation** (if you changed APIs):

   ```bash
   make mentos_documentation
   ```

   (Requires Doxygen; see output of `cmake ..` for detection.)

3. **Check for errors**:
   - No compilation warnings
   - No runtime errors
   - Test edge cases

### Submitting PR

1. **Push to your fork**
2. **Open pull request** on GitHub
3. **Fill out PR template**:
   - Description of changes
   - Related issues (if any)
   - Testing performed
   - Checklist (build succeeds, tests pass, etc.)

### PR Title Format

```text
<type>(scope): Brief description (#issue-number)
```

Example:

```text
feature(scheduler): Implement CFS scheduler (#42)
```

### PR Description Template

```markdown
## Description
Brief description of what this PR does.

## Related Issues
Fixes #123
Related to #456

## Changes Made
- Added X feature
- Fixed Y bug
- Improved Z performance

## Testing Performed
- Built successfully on Ubuntu 22.04
- Tested manually with `make qemu`
- Ran test suite with `make qemu-test`
- All tests pass

## Checklist
- [ ] Code follows project style guidelines
- [ ] Comments added for complex logic
- [ ] Documentation updated (if applicable)
- [ ] Tests added/updated (if applicable)
- [ ] Builds without warnings
- [ ] Tested on QEMU
```

### Review Process

1. **Maintainers review** your code
2. **Address feedback** - Make requested changes
3. **CI checks** - Automated builds and tests run
4. **Approval** - Maintainer approves PR
5. **Merge** - PR is merged to main/develop

## Testing

### Manual Testing

```bash
make qemu
# Test your feature interactively
```

### Automated Testing

```bash
make qemu-test
```

Tests are in `userspace/tests/`. Add tests for new features:

```c
// userspace/tests/t_myfeature.c
#include <stdio.h>
#include <assert.h>
#include <myfeature.h>

int main(void)
{
    int result = my_function(5);
    assert(result == expected_value);
    
    printf("✓ Test passed: my_function\n");
    return 0;
}
```

Add to `userspace/tests/CMakeLists.txt`:

```cmake
set(TEST_LIST
    # ... existing tests ...
    t_myfeature.c
)
```

## Documentation

### Code Documentation

Use Doxygen-style comments:

```c
/**
 * @brief Brief description
 *
 * Detailed description of what the function does,
 * any important notes, or algorithms used.
 *
 * @param param1 Description of parameter 1
 * @param param2 Description of parameter 2
 * @return Description of return value
 */
int my_function(int param1, char *param2);
```

### Wiki Documentation

Contributing to the wiki:

1. Update relevant wiki pages for your changes
2. Add examples and usage instructions
3. Update navigation links
4. Use clear, beginner-friendly language

## Code Review Guidelines

When reviewing PRs:

1. **Be constructive** - Suggest improvements, don't just criticize
2. **Be specific** - Point to exact lines, explain concerns
3. **Be respectful** - Remember there's a person behind the code
4. **Focus on**:
   - Correctness
   - Style consistency
   - Performance concerns
   - Security issues
   - Documentation quality

## Bug Reports

### Reporting Issues

When filing a bug report, include:

1. **Title**: Clear, specific description
2. **MentOS version**: Git commit hash or release version
3. **Environment**: OS, compiler version, QEMU version
4. **Steps to reproduce**:

   ```text
   1. Build with: cmake .. -DSCHEDULER_TYPE=SCHEDULER_CFS
   2. Run: make qemu
   3. Execute: ls /proc
   4. Observe crash
   ```

5. **Expected behavior**: What should happen
6. **Actual behavior**: What actually happens
7. **Logs/errors**: Include relevant output
8. **Screenshots** (if applicable)

### Bug Report Template

```markdown
**MentOS Version**: `git rev-parse HEAD` output

**Environment**:
- Host OS: Ubuntu 22.04
- Compiler: GCC 11.3
- QEMU: 6.2.0

**Description**:
Brief description of the bug.

**Steps to Reproduce**:
1. Step one
2. Step two
3. ...

**Expected Behavior**:
What you expected to happen.

**Actual Behavior**:
What actually happened.

**Logs**:
<paste relevant logs here in a code block>

**Additional Context**:
Any other information that might be helpful.

```

## Feature Requests

When requesting a feature:

1. **Describe the feature** - What you want added
2. **Use case** - Why it's useful
3. **Priority** - High/Medium/Low
4. **Willing to implement?** - Can you contribute this?

## Communication

- **GitHub Issues**: Bug reports, feature requests
- **Pull Requests**: Code discussions
- **Commit messages**: Clear, descriptive

## Recognition

Contributors are recognized in:

- **README.md** - Contributors section
- **Git history** - Your commits are permanent
- **Release notes** - Significant contributions mentioned

## Questions?

- **Wiki**: Check existing documentation
- **Issues**: Search existing issues
- **Ask**: Open a new issue with your question

## License

By contributing, you agree that your contributions will be licensed under the same license as MentOS (check LICENSE.md).

---

Thank you for contributing to MentOS! 🎉

Back to the [[Home]] page.
