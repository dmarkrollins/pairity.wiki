# Contributing to Pairity

## About

This document provides a set of best practices for Pairity contributions - bug reports, code submissions / pull requests, etc.

## Submitting bugs

Before submitting a bug, please do the following:

### Perform basic troubleshooting steps:

Make sure you're on the latest version. If you're not on the most recent version, your problem may have been solved already! Upgrading is always the best first step.

Try older versions. If you're already on the latest release, try rolling back a few minor versions (e.g. if on 1.7, try 1.5 or 1.6) and see if the problem goes away. This will help the devs narrow down when the problem first arose in the commit log.

Try switching up dependency versions. If the software in question has dependencies (other libraries, etc) try upgrading/downgrading those as well.
Search the project's bug/issue tracker to make sure it's not a known issue.

### What to put in your bug report

Make sure your report gets the attention it deserves: bug reports with missing information may be ignored or punted back to you, delaying a fix. The below constitutes a bare minimum; more info is almost always better:

- What version of the core programming language interpreter/compiler are you using? 

- What operating system are you on? Windows? (Vista? 7? 32-bit? 64-bit?) Mac OS X? (10.7.4? 10.9.0?) Linux? (Which distro? Which version of that distro? 32 or 64 bits?) Again, more detail is better.

- Which version or versions of the software are you using? Ideally, you followed the advice above and have ruled out (or verified that the problem exists in) a few different versions.

- How can the developers recreate the bug on their end? If possible, include a copy of your code, the command you used to invoke it, and the full output of your run (if applicable.)

## Contributing changes

### Version control branching

Always make a new branch for your work, no matter how small. This makes it easy for others to take just that one set of changes from your you, in case you have multiple unrelated changes floating around.

Don't submit unrelated changes in the same branch/pull request! We will reject your awesome bugfix because the feature you put in with it needs more review.

Bug fixes should be based on the branch named after the oldest supported release line the bug affects.

E.g. if a feature was introduced in 1.1, the latest release line is 1.3, and a bug is found in that feature - make your branch is based on 1.1. 

Note that depending on how long it takes for the dev team to merge your PR, the copy of master you worked off of may get out of date! If you find yourself 'bumping' a pull request that's been sidelined for a while, make sure you rebase or merge to latest master to ensure a speedier resolution.

### Code formatting

Pairity uses eslint - see the /.eslintrc.js file to view active options. In VSCode for example, you will want to install the ESLINT plugin if you have not already done so. Atom also can support ESLINT as do other editors.

### Documentation isn't optional

It's not! PRs without documentation will be rejected. And by "documentation" we mean:

New features should ideally include documentation and useful example code snippets where applicable.

All submissions should have a changelog entry crediting the contributor and/or any individuals instrumental in identifying the problem.

### Tests aren't optional

Any bugfix that doesn't include a test proving the existence of the bug being fixed, may be suspect. Ditto for new features that can't prove they actually work.

We've found that test-first development (TDD) really helps make features better architected and identifies potential edge cases earlier instead of later. Writing tests before the implementation is strongly encouraged.

We've decided to put all our tests in the /testsuite. Please put your tests there.

## Preparing your Fork

- Hit 'fork' on Github, creating e.g. yourname/pairity.
- Clone your project: git clone git@github.com:yourname/pairity
- `cd pairity`
- Create a branch: `git checkout -b foo-the-bars 1.3`

## Making your Changes

- Add change log entry crediting yourself.
- Write tests expecting the correct/fixed functionality; make sure they fail.
- Hack, hack, hack.
- Run tests again, making sure they pass -> `npm run test`
- Commit your changes: `git commit -m "Foo the bars"`

## Creating Pull Requests
- Push your commit to get it back up to your fork: `git push origin HEAD`
- Visit Github, click handy "Pull request" button that it will make upon noticing your new branch.
- In the description field, write down issue number (if submitting code fixing an existing issue) or describe the issue + your fix (if submitting a wholly new bugfix).
- Hit 'submit'! And please be patient - the maintainers will get to you when they can.
