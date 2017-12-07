**DRAFT, this is not by any means definitive -- other devteam members please edit**

# Submitting a pull request

The normal mode of contributing to crawl is to submit a Pull Request (PR) on github. The technical parts of this process are fairly standard for any github-hosted project.  We also will accept patches uploaded to mantis (for small changes, at least).

*Setting expectations*.  We welcome community contributions to crawl, and github pull requests are the preferred form.  However, since crawl is an entirely volunteer project, and the development team's available time fluctuates, the speed of the process may vary.  In addition, some PRs may not be accepted.  See **Hints** and **A note on major contributions** below.

## A typical example of the process

1. You clone the crawl repository and make your changes in a branch on your cloned repository.
    * Observe the code style guidelines and commit message style guidelines (72 char width, line between title and body, bug # or reporter in title).
    * Include a contentful commit message for every commit. It's fine if a PR comment duplicates this, but the priority for explaining the changes should be in the commit messages themselves.  (A common mistake is to put the motivation only in the PR comment.)
2. You open a PR in the main repository based on your branch.
3. Some member(s) of the devteam reviews the commit, probably asking some questions and making some suggestions for changes. This unfortunately happens at the pace of devteam availability, which can fluctuate.
4. You make some changes to your branch and push, which will automatically update the PR.
    * Devteam members won't make changes in a PR branch, and force-pushing to this branch is fine. However, in some cases where changes were requested it can be useful for us to see the commit sequence (and some devteam members prefer this for newer contributors).  There's no requirement to rebase changes.
    * In branches we generally prefer rebasing on master rather than merge commits.  But we can do this ourselves when merging.
    * Steps 3-4 may repeat.
5. If all goes well, a devteam member merges the PR.
    * This will typically involve a rebase, and the devteam member may tweak some details of the commit(s) at this time, and potentially squash commits.

## Hints

* It is often a good idea to chat about even small changes with some devteam members, especially if you are new to the dcss codebase or to game design.  The best place for this is in the ##crawl-dev IRC channel on freenode.
* PRs that have good commit messages and conform to style guidelines tend to get merged faster, all things being equal.
* PRs that fix bugs are very likely to get merged in some form (though you may receive suggestions for alternative strategies for fixing the bug).
* PRs that change gameplay in particular need to be carefully thought out, and ideally, discussed with members of the devteam ahead of time.
    * Think carefully about what you want the change to accomplish, and provide justification in the commit message(s).
    * Think carefully about whether a change might lead to something surprising being optimal.
    * Think carefully about how the change will be received by both extremely strong players and by new players.
    * If the change is in response to a strong opinion or reaction that you have to some aspect of crawl, consider whether your opinion is likely to be universal or obvious.  It's best if you can be dispassionate about proposed changes.
* Community members often talk about "the devteam" as if it's a single entity with one specific set of plans, beliefs, aesthetics, etc.  This view is not correct, and so you should be aware that one response you get to a proposal (be it positive or negative) doesn't necessarily indicate the views of the whole devteam, or preclude an opposite response from some other devteam member.

## A note on major contributions

We do welcome major contributions that introduce something substantially new (e.g. gods, species, UI overhaul, etc), and many contributed patches along these lines have made it in to the game.  However, many haven't, and the bar for getting such a change into a stable release of dcss is high.  If you would like to make such a change, you should go into it prepared for the possibility that it won't make it, and that if it does, it will make it in a substantially revised (perhaps unrecognizable) form.  You should also be prepared for the contribution to involve a process, with potentially many revision cycles.

If your goal is getting something into stable (see below for a definition of "stable"):
* We generally recommend against a new god, species, role, branch, or anything of this scope being your first contribution.
* You will need to be responsive in a positive way to feedback, including critical feedback.
* You will need to be prepared for the latter parts of the acceptance process being rather detail-oriented, making sure all the UI elements work as expected, checking all the special cases you can think of, etc.  If you don't do this part some devteam member would need to.

N.b. this is open-source software, your goal doesn't have to be getting a change into stable!  Many devteam members are happy to talk to fork developers, or people just developoing something for fun.

### Branches, experimentals, trunk, stable

One potential path for a new major-ish contribution (and some contributions from inside the devteam) is branch -> experimental -> trunk -> stable.

**Branch**: a git branch that has some set of proposed changes on it.  A github PR is a special kind of branch.

**Experimental**: sometimes server operators are willing to make a special version of the game to test out some feature, which takes the form of an experimental version on that server.  Games in experimentals are indexed by sequell and do get a fair amount of play, but much less than trunk.  All that is needed to have an experimental version is a branch that doesn't crash too much, and the goodwill of a server operator.  This is not typically used for small changes.

**Trunk**: the current unstable testing ground for new features or changes to crawl; if you have a PR merged it will go into trunk.  Many online players play trunk, so something being tested in trunk receives wide exposure.  A feature being in trunk is *not* a guarantee that it will make it into stable, and anything complicated enough will usually need iteration in trunk.  Sometimes features that do make it are trunk-only for multiple stable release cycles.

**Stable**: stable versions of crawl are released on a ~6month cycle, coinciding with a tournament; each stable release takes the form of a branch off of trunk at the time of release, and will receive mainly bugfix patches from that point.  Online players play both stable and trunk, and offline players predominantly play stable.