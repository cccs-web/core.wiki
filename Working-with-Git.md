## Notes on using Git to set-up the CCCS website

-  initialized empty Git repository in /var/www/ by running `git init`
- [attempted to link server and GitHub repositories](https://help.github.com/articles/create-a-repo) using `git remote add origin https://github.com/cccs-web/core.git`
  - error: src refspec master does not match any.
  - error: failed to push some refs to 'https://github.com/cccs-web/production.git'
- [attempted to import and link](https://help.github.com/articles/importing-an-external-git-repository) 'core' repo using `git clone --bare https://githost.org/extuser/repo.git` followed by `git push --mirror https://github.com/ghuser/repo.git`
  - remote: error: refusing to delete the current branch: refs/heads/master To https://github.com/cccs-web/production.git ! [remote rejected] master (deletion of the current branch prohibited)
  - error: failed to push some refs to 'https://github.com/cccs-web/production.git'
- cloned 'production' repo using `git clone git://github.com/cccs-web/core.git`
  - Success.

## Additional Notes Regarding Git Usage from Paul

Git is a truly excellent tool for managing a collection of files that change over time.

There is a lot of over complicated stuff on the web about using this or that branching strategy. It is better to understand what commits and branches are and use them as necessary.

Read [this](http://git-scm.com/book/en/Git-Branching-What-a-Branch-Is) and [this](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging). Stay with them. They will help you save time and work more efficiently but they do require a careful read (and possibly a reread). You'll need about half an hour and you may want to experiment (remember you can create a git repo locally just by making a folder, changing to that folder and calling 'git init').

I think in simple terms with branches:

There is a master branch which should be the main-line of development. It should aim to be stable at all times and its head is always the 'latest stable build'.

If there is a release, create a tag for it.

If there are release fixes or updates, branch from the tag (a tag is just a label for a commit).

Other than that, make branches for whatever is convenient. If you want branch history (e.g. to identify a set of commits as relating to each other) be sure not to fast forward back int master (use git merge --no-ff ...) so that the branch knowledge is retained. If that makes no sense to you, go back and read the above guides again ;)

Once production becomes live and changes less frequently, we might tag the production builds but with just one target website, this is generally overkill. The current commit on the production working copy is our tag - the only advantage of creating a named tag is that we can easily go back to that tagged state if necessary.

## GitHub Labels

| Label | Meaning |
|-------|---------|
| bug | |
| data | |
| duplicate | |
| enhancement | |
| help wanted | |
| high priority | |
| invalid | |
| low priority | |
| question | |
| urgent | |
| wontfix | |