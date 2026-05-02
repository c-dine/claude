# Refactor File Command

Refactor the specified file following strict code quality guidelines without creating new files.

FILE TO REFACTOR: `$1`

## Guidelines to Follow

### Function Length Guidelines
- **Ideal Length**: 5-15 lines of code
- **Maximum Length**: 20 lines (excluding comments and blank lines)
- **Complex Functions**: Break into smaller, focused functions using composition

### Function Order
IMPORTANT Organize functions in execution order:

```javascript
function1 {
    function2();
    function3();
}
function2 {
    function4();
}
function4 {}
function3 {}
```

### Naming Guidelines - Avoid Generic "Trash Terms"
Avoid vague words: process, handle, manage, do, perform, execute, run, work, data, info, object, thing, item, stuff, task, operation, content

**Naming Rules:**
1. Use precise, descriptive words that clearly indicate role/action/meaning
2. Connect names to domain/context (`sendInvoiceEmail` not `sendTask`)
3. Prioritize clarity over brevity - names should be self-explanatory
4. Avoid black-box abstractions unless necessary (`PaymentRetryHandler` not `Handler`)
5. Maintain consistency across codebase

### Design Principles
- **SOLID**: Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion
- **KISS**: Keep It Simple, Stupid
- **DRY**: Don't Repeat Yourself
- **YAGNI**: You Aren't Gonna Need It
- **DO NOT OVER ENGINEER**: Prefer simple, straightforward solutions

## Refactoring Process

1. **Read and analyze** the target file thoroughly
2. **Identify issues**:
   - Functions exceeding 20 lines
   - Generic/vague naming
   - Code duplication
   - SOLID principle violations
   - Over-engineered solutions
3. **Refactor systematically**:
   - Break large functions into focused, single-responsibility functions
   - Rename functions/variables with descriptive, domain-specific names
   - Extract repeated logic into utility functions
   - Reorganize functions in execution order
   - Simplify over-engineered code
4. **Preserve functionality** - no behavioral changes
5. **Maintain existing imports/exports** - no new file creation

## Constraints
- **NO new file creation**
- **NO external dependencies addition**
- **NO behavioral changes**
- **PRESERVE all existing functionality**
- **MAINTAIN backward compatibility**

## Comments
Remove all comments from the file

Focus on improving readability, maintainability, and code organization within the single file.