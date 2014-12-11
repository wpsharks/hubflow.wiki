It's really simple. Just install the hubflow tools (as per the instructions: https://github.com/websharks/hubflow#installation-websharks-flavor). When that's done, go into your repo directory (via CLI) and type `git hf init`. That's it! Now you're setup with the HubFlow tools for that repo.

---

So, let's say you wanted to start working on a specific GitHub Issue... say `#18`. You'd just type `git hf feature start 18`. That will create the `feature/18` branch and switch you to it (it will do some other stuff too, just read the output from that command).

Now you can start making your commits to that branch (`git commit`) and pushing them via `git push`. If you need to switch to a different feature branch, you can just use `git checkout some-branch` and then `git checkout feature/18` when you're ready to return to that feature branch.

When you're finished making commits and the `feature/18` branch is ready to be merged back into the main development branch (`000000-dev`), you go onto GitHub.com and create a Pull Request for that `feature/18` branch. That lets others review the code and make suggestions about what should be changed/added. If something does need to be changed/added, you just make the commits to the `feature/18` branch, commit, and push, and that will add them to the Pull Request.

When the Pull Request is ready to be merged, you can just type `git hf feature finish -f 18`. This will merge the Pull Request on GitHub and return you to the `000000-dev` branch (it also does some other stuff to keep things updated; but basically that command is the same as clicking the "Merge Pull Request" button on GitHub; if you prefer to click the button on GitHub, or if someone else merges the Pull Request, you can just type `git hf feature finish 18` (without the `-f` option) to keep your local repo synced up).

It sounds complicated, but once you do it a few times it makes things _so_ simple. It also helps avoid forgetting steps, since the HubFlow commands take care of all the steps when you run the command.