It's really simple. Just install the hubflow tools (as per the instructions: https://github.com/websharks/hubflow#installation-websharks-flavor). When that's done, go into your repo directory (via CLI) and type `git hf init`. That's it! Now you're setup with the HubFlow tools for that repo.

**Special Note on Synchronized Repos**

If you're working on a project that has two repos, e.g., a repo for the Lite version and a repo for the Pro version (e.g., `s2member` and `s2member-pro`), and you're using the Lite repo on GitHub as the primary repo for tracking Issues for both versions, then you'll want to use the WebSharks Flavored HubFlow feature called Synchronized Repos.

Here's how that works:

Let's say someone opens an Issue on GitHub under the s2Member repo for a feature request that you decide should be both an s2Member _and_ an s2Member Pro feature. In this case, you'll need to create feature branches on both repos (`s2member` and `s2member-pro`). 

To simplify this scenario (where you have two repos, one public and one private, and where you're tracking issues for both repos from just one repo on GitHub), we can setup synchronized repos with HubFlow. From within the primary repo (in this case, `s2member`), run the setup command with the `-asf` options:

`git hf init -asf`

That command will initialize the HubFlow tools in the current repo and prompt you for changes to the defaults--just accept all the defaults (press return), but when you get to the prompt that asks for the path to the synchronized repo, enter the path to the `s2member-pro` repo (e.g., `../s2member-pro/`).

Now, whenever you run a HubFlow command from the `s2member` repo, that command will be run again from the `s2member-pro` repo. That means if we run `git hf feature start 18` to start a feature branch, it will create the feature branch on _both_ repos. The same goes for any other HubFlow command you run.

### Working with feature branches

So, let's say you wanted to start working on a specific GitHub Issue... say `#18`. You'd just type `git hf feature start 18`. That will create the `feature/18` branch and switch you to it (it will do some other stuff too, just read the output from that command).

Now you can start making your commits to that branch (`git commit`) and pushing them via `git push`. If you need to switch to a different feature branch, you can just use `git checkout some-branch` and then `git checkout feature/18` when you're ready to return to that feature branch.

When you're finished making commits and the `feature/18` branch is ready to be merged back into the main development branch (`000000-dev`), you go onto GitHub.com and create a Pull Request for that `feature/18` branch. That lets others review the code and make suggestions about what should be changed/added. If something does need to be changed/added, you just make the commits to the `feature/18` branch, commit, and push, and that will add them to the Pull Request.

When the Pull Request is ready to be merged, you can just type `git hf feature finish -f 18`. This will merge the Pull Request on GitHub and return you to the `000000-dev` branch (it also does some other stuff to keep things updated; but basically that command is the same as clicking the "Merge Pull Request" button on GitHub; if you prefer to click the button on GitHub, or if someone else merges the Pull Request, you can just type `git hf feature finish 18` (without the `-f` option) to keep your local repo synced up).

It sounds complicated, but once you do it a few times it makes things _so_ simple. It also helps avoid forgetting steps, since the HubFlow commands take care of all the steps when you run the command.