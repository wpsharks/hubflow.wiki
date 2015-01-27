# Basic Git Workflow Concept

Each feature branch (which are also used for bugs) should have an associated GitHub Issue. Then, the branch name becomes `feature/#123`, where `#123` is the GitHub Issue number. Then, when you're committing changes for that Issue, you make sure to reference that issue somewhere in your commit, that way the commit shows up on the GitHub Issue and people can follow the progress.

For example, a commit message might look like this:
```
Working to add feature X to routine Y.

See websharks/repo#123
```

Then, that commit would get attached to the GitHub Issue `#123` and would show up on that issue.