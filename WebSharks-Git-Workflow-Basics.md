# Basic Git Workflow Concept

Each feature branch (which are also used for bugs) should have an associated GitHub Issue. Then, the branch name becomes `feature/#123`, where `#123` is the GitHub Issue number. Then, when you're committing changes for that Issue, you make sure to reference that issue somewhere in your commit, that way the commit shows up on the GitHub Issue and people can follow the progress.

For example, a commit message might look like this:
```
Working to add feature X to routine Y.

See websharks/repo#123
```

Then, that commit would get attached to the GitHub Issue `#123` and would show up on that issue.

## Basic Example in Git

```
$ git clone --recursive https://github.com/websharks/[repo]
```

```
$ git checkout -b 'feature/#123'
```

Do some work and make improvements/changes. When you're ready to commit changes:

```
$ git add --all
$ git commit -m 'Updating XYZ Component; see: websharks/repo#123'
$ git push
```

Now visit GitHub and create a Pull Request that is a request to merge `feature/#123` into `000000-dev`. If you visit the home page for the repo on GitHub, you should see a yellow banner across the top inviting you to submit a pull request with the most recent branch that you pushed; so this makes finding your way easy.