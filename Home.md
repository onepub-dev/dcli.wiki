# Welcome to the dshell wiki!

## Contributing

The process for contributing to DShell is pretty standard.

Fork this github project and clone it to your local system.

Check the list of Issues for any open enhancements marked as help wanted.

If you are working on an issue add a comment to the issue so that other people
know that its underway.  Make note of when you hope to complete the task so we
know if the effort has gone stale.

Make your code changes and submit a Pull Request.

## No Futures
You are likely to need to use futures under the hood but the user level API that DShell exposes MUST not expose any futures.
Use waitForEx to absorb any futures.


## Exceptions and exit code
All exceptions thrown MUST be derived from DShellException.

Invalid command line arguments MUST throw an exception that derives from  CommandLineException

exit codes are pure evil and they are the reason Exceptions were invented.

If any OS command is called and it returns a non-zero exit code then you MUST throw an exception derived from DShellException.

## Global Settings
The Settings class is the correct place to store any global settings.

Note: 
* dshell uses strong mode and as such ALL code MUST be fully typed. 
* Use of dynamic is almost never acceptable.

# Things to check:
* Ensure that your code has been formatted using drtfmt.
* Ensure that you code has no warnings or errors with the exclusion of TODOs.
* Comment your code.
* Document any methods/functions/classes that are exposed as part of the public API
* Ensure that methods/functions are short and readable. Split your methods if they start getting a large.
* Include unit tests for your code.
* Ensure that your code doesn't break any existing unit tests.
* Use good function names and variables. Abbreviations are rarely acceptable.
* Be nice to your mother.
*

## The development cycle
Start by forking the dshell project on git hub

https://help.github.com/en/github/getting-started-with-github/fork-a-repo

Now clone the fork to your local machine:

```
cd ~
git clone https://github.com/YOUR-USERNAME/dshell
```

You are now ready to start making a contribution to DShell.

As a developer and user of Dshell you will want to maintain a running version of Dshell. Ideally you want to this to be your current source code when you are running tests and the latest stable build when you are not actively developing.

The dshell source code ships with a no. of tools (written in dshell) to help you cycle between developer and user mode.

The dshell tools are located under the dshell/tool directory.

### activate_local.dart

Running activate_local will update your dshell install to use your local source rather than the dshell installed into your pub-cache.

You MUST NOT run activate_local from within the dshell directory!!!

To run activate_local:

If your dshell development tree is located at ~/dshell
```
cd ~
dshell/tool/activate_local.dart --path ~/dshell
```

To switch back to the pub-cache version of dshell
```
pub global activate dshell
```

## Running unit tests.

Running DShell unit tests can be a little tricky as they perform write operations on your file system.
In particular the install unit tests will delete your dshell installation which is rather inconvenient.

DShell ships with a number of tools to help you manage this problem.

DShell unit tests are split into two folders.
`dshell/tests` is the standard location for unit tests. 
You can run these unit tests from within vscode using the standard unit test tools.

These unit tests all write to your `/tmp` folder and are safe to run.

You can also run the unit tests from the cli by running:

```
cd ~/dshell
tool/run_unit_tests.dart
```
Alternatively you can run the unit tests from a docker container as noted below.

## install unit_tests.
The install unit_tests are located under `dshell/test_install`

These unit tests are, by design, destructive as they need to delete your current dshell install and recreated it.

To avoid interfering with your local system the Dshell source includes a number of docker containers to run your unit tests.

Under the `dshell/docker` folder you will find docker containers and dshell scripts to run those containers.

To run the install unit_test there are two containers and two dshell scripts.

`install.local.df and install.local.dart`

The install.local pair allow you to run the unit tests using your local dshell source.
To run the install unit tests run:
```
cd dshell/docker
./install.local.dart
```

`install.clone.df and install.clone.dart`

This pair runs the install scripts by first cloning the git repo and running the scripts against the cloned repo.

The docker file pulls the repo from the main dshell github site. You may want to modify the repo to point to your forked repo.

To run the dshell install unit tests from the cloned git repo run:

```
cd dshell/docker
./install.clone.dart
```

## Raising a Pull Request (PR)

https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request

Your PR should be created on a separate branch to allow it to be merged and tested against the DShell repository before we merge it into the DShell main branch.

To have your code changes accepted into the main DShell repository on github you will need to create a PR.


## Releasing code

### formatting your code.
Start with the simple bits by formatting your code.

DShell requires that all code be formatted with dartfmt.

DShell source contains at tool to format all of the code to the required standard.
To format your code before committing it:
```
cd dshell
dshell/tool/format_code.dart
```

### Creating a release
NOTE: the release script is still being developed an at this point in time is still not functional.

To create a release of Dshell we provide a release script.

To run the release script:
```
cd dshell
tool/release.dart
```

The release script preforms a number of operations including:
* Incrementing the version no.
* formatting code
* generating release notes
* checking that all code is committed
* pushing the release
* git tagging the release with the new version no.
* publishing the the new release to pub.dev





