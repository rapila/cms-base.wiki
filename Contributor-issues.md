## Issue levels

The following issue levels exist. Each issue must be assigned a level before a fix can be developed. Which level an issue is in determines for which versions (See [[Managing versions|Contributor-Version-Management]]) a patch has to be developed.

### Security

- **Types of bugs**: Security holes that put data in danger of being accessed from unauthorized people.
- **Fix for**: all affected versions.
- **Example**: User may use some detail widget via JSON to save to a model which he does not have the roles for.

### Breakage

- **Types of bugs**: Things that break badly: make the system unusable when not intervened (manually fixing the database, etc).
- **Fix for**: all supported and current affected versions.
- **Example**: Admin provides a way to create pages w/o page string and then breaks when displaying UI which would make the page impossible to delete.

### Low Impact

- **Types of bugs**: Very light fixes (no schema changes, no new/changed behvaiour, no unit tests have to change).
- **Fix for**: all current affected versions.
- **Example**: `admin.css` change.

### Bug

- **Types of bugs**: Normal bugs (changed behvaiour, changed unit tests, no schema changes).
- **Fix for**: Current Minor, Unreleased Major.
- **Example**: Indirect references not removable.

### Feature

- **Types of bugs**: New features.
- **Fix for**: Current Minor, Unreleased Major.
- **Example**: Better interface for taggging.

### Schema

- **Types of bugs**: Changes in the database schema.
- **Fix for**: Unreleased Minor, Unreleased Major.
- **Example**: New table, new column.

### Light Refactoring

- **Types of bugs**: Non-user-visible changes that make living with the code easier.
- **Fix for**: Unreleased Minor, Unreleased Major.
- **Example**: Backwards-compatible addition of a fluent API to an existing class.

### Heavy Refactoring

- **Types of bugs**: Major changes in the user-visible (or developer-visible) parts of Rapila.
- **Fix for**: Unreleased Major.
- **Example**: New admin interface.
- Note: Backwards-incompatible API changes always have to be set to the heavy level.