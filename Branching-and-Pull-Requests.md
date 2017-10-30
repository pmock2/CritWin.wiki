## Branching Hierarchy

* Master - This is our "release" branch. A pull request into the master branch should also come with a new release number and all code should immateriality be FTP'd to the live server.

* Dev - This is the branch that all developers code will be merged into. Eventually, we'd like to make a second level of a dev branch for individual projects to be pushed to. Dev is merged into the master branch.

* Personal Branch - This is your personal branch that you can commit and push to as often as you'd like. You'll push your changes periodically to the develop branch. This merge is done through a pull request.

### Cloning and Branching
In order to make local code changes, you'll need to make your own personal branch. Before you make a branch, try and let someone else on the team know, so that they can help you if you have any questions, or if its just a bad time to try and pull. In most occasions, you'll want to branch from the dev branch, however, if you're working alongside someone else, it is acceptable to branch directly from their personal branch.


## Pull Requests

In order for other developers to gain access to your code changes, you'll need to merge your code with into the develop branch. This is done through a pull request. All that means is that you are letting other developers know that you are ready for the dev branch to "pull" your code. Before your code is merged, GitHub will automatically check for any merge conflicts. Any important merge conflicts should be discussed with other developers. If there are no conflicts, either go ahead and process the pull request, or assign the process to someone else on the team.