> This document needs cleanup and review.

---

So when you're ready to do a release, that is when the `000000-dev` branch is in a state you're happy with and you'd like to create a release from it, you simply `git checkout 000000-dev` and then `git hf release start 141210` (`141210` being the version number for the release). That will create a `release/141210` branch for you and switch you to that.

From there, I usually go through a beta testing phase where I'll release that as the RC1, wait a few days for any bugs to be found, and if there's anything to fix I simply commit to the `release/141210` branch. You may want to skip that Release Candidate step, in which case you won't wait; you'll just proceed to the next step: When I'm happy with the state of the release branch and I'm ready to actually make an official release, I run `git hf release finish 141210`. That merges the `release/141210` branch into the `master` branch (the branch that represents the latest public release). It also merges `release/141210` into the `000000-dev` branch, just in case you committed any additional fixes since starting the release.

Running the `git hf release finish` command also tags the `master` branch with a release tag (e.g., `141210`).

That's it from the command-line side of things.

---

There are other things involved with doing a release. These are things that I like to do in order to stay organized. Highly recommended!

I keep a Release draft on GitHub called `Next Release`, which I use as a changelog for the upcoming release. (e.g. https://github.com/websharks/s2clean/releases) As changes are merged back into the `000000-dev` branch (e.g., via `git hf feature finish`), I will go into my `Next Release` release draft and add a new changelog entry for that change. This _really_ helps when it comes time to do a release. If you don't keep a running changelog, then you'll need to go back through all the issues/commits/pull-requests to figure out what changes occurred in that release).

When I've made a new release (via `git hf release finish`), I edit my Next Release draft and change its title to the version number, e.g., `v141210`. I also create a tag called `141210` and select the `master` branch for the tag. Then, I'll attach a publicly-usable zip file with the release (i.e., the plugin or theme without any `.git` files or other development stuff; basically the zip file you'd normally get from WordPress.org) to the Release and then hit Publish.

See also for examples: https://github.com/websharks/quick-cache/releases

You may also want to follow the convention I use for the changelog, where I try to always reference the GitHub issue related to the changelog entry. That REALLY helps if you ever need to go back and research how or why something was changed in the code.

---

And you should see the checklists I have for doing releases... I've got like 5 different checklists, each with dozens of steps, detailing _exactly_ every single step necessary for doing all kinds of stuff I do regularly.

```
https://websharks.slack.com/files/raamdev/F035Q0BCW/2014-12-10_20-15-10.png
https://files.slack.com/files-pri/T02BXTA1V-F035ND1P3/2014-12-10_20-15-30.png
https://websharks.slack.com/files/raamdev/F035ND51Z/2014-12-10_20-15-55.png
https://websharks.slack.com/files/raamdev/F035Q1672/2014-12-10_20-21-19.png
```

`[Software]` gets replaced with `Quick Cache` or `WP Redirects` or whatever the name of the thing I'm working on is, and `[TEMPLATE]` gets replaced with `v141210` or whatever the version number is for that release (if applicable).

