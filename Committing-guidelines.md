Commit messages are a golden opportunity to give people context on what you are adding to the codebase. These are some guidelines to make sure everyone is using them consistently.

## Subject line format
Your subject line (the commit _title_) should be a concise **_summary_** of the changes being submitted. Be specific and precise, and avoid getting into minuteness - additional context, if needed, should be added in the detailed commit description, not here.

**Please keep the subject line under 70-75 characters**. This encourages conciseness and ensures the summary is rendered fully in a diverse range of environments.

**Good:**
```
Add the user's fetch information in a global multidimensional array instead of a local one.
```
**Bad:**
```
Fixed scope bugs.
```

## Commit description format

In most cases - except for the most trivial changes, a commit description (or "_body_") is necessary in order to include additional context (such as _how_ and _why_ a certain change - or set thereof - was implemented). Be descriptive and provide as much information as required, while also striving to minimize excessive verbosity.

Commit descriptions can have any arbitrary number of lines, within reason - use your best judgement. Does your description refer only to things that are actually relevant to the changes being made?

Also note that, unlike the commit summary, there is **no** restriction imposed on the commit description character length. Here as well, we expect contributors to use their best judgement, by using line breaks and blank lines where it makes sense.

1. **Use standard markdown**, don't mix styles. Check a markdown cheatsheet before committing if you're not sure.
2. **Include relevant information and context where you can**, to allow us to quickly see the purpose of the commit. Don't be too verbose - be specific and concise.
3. **Write in the infinitive, not in the past** - i.e. write "Add user details to global scope and fetch on load" rather than "Added user details to global scope and fetched on load"

If your change is small enough to not have a commit body, i.e. your subject line can describe your changes, then it's okay to commit without one. If you're making significant changes that require more explanation then you must include the commit body.

## Single-purpose commits
Each commit you make should do _one_ thing. Try to make sure all changes in the commit are all for the same purpose - one refactoring, or one feature, etc. If you have more changes to make, split them up into multiple commits.

## Testing your commits
**Commits on development branches** _need not_ pass tests every time. Particularly if you're writing your tests first and then developing features, it can be helpful to create a commit where tests don't pass.

**Merges and commits to master** _must_ pass the tests every time. The master branch is considered the stable channel - anything on there should be suitable for a production deployment. Commits should generally not be made directly to master - only organisation and repository administrators have the ability to, and should avoid doing so if at all possible.