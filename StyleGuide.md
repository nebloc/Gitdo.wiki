# Style Guide for Task Annotations
Often, when the language itself is not strict (i.e. Golang), development teams will have style guides to keep consistency in a product. An example of this can be found in [this repository](https://github.com/google/styleguide) of Google’s open-sourced style guides. Although style guides cover how to write comments for code ([see here](https://github.com/google/styleguide/blob/gh-pages/objcguide.md#comments)), they do not cover writing task annotations. 
I believe this should be added for developers to better understand the tasks they refer to, and allow for further and better development of programming tools.


## Restrictions
- Should be short. A required paragraph of explanation will mean that developers will not use the style.
- Should not be complicated to the point where a developer has to stop and look it up.
- Should contain explicit ways of including metadata that can be understood by anyone with the style guide. Data such as, the target code, the author, the intended reader, etc.

- - - -
## Example
#### Bad 
`// TODO clean up` 
* Need source code to know what it refers to.
* Need to understand the code before knowing what needs cleaning.
* May not know what it refers to by ‘clean up’.
* Don’t know if the author intends to do it, or whether it is an invite for others to fix.
* Don’t know the importance or implications of not completing the task.

#### Good
`// TODO(!bradfitz): refactor Foo() for new bar specification`
* If explicit in style guide, bradfitz will be author or target. -> suggesting target as the author is already captured and found easily with `git blame`.
* `!` shows importance of task, see [Importance] section.
* Know which part of the source code it is addressing, or at least a good clue.
* We know exactly what needs to be done and why it needs to be done. 

- - - -
# Importance
Suggestions

* `// TODO: Foo Bar` - Normal.
* `// TODO!: Foo Bar` - Important.
* `// TODO!!: Foo Bar` - Very important.
* `// TODO?: Foo Bar` - Unsure if needed.

