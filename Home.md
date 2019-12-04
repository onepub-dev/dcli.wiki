Welcome to the dshell wiki!

Contributing
The process for contributing to dshell is pretty standard.

Fork this github project and clone it to your local system.

Check the list of Issues for any open enhancements marked as help wanted.

If you are working on an issue add a comment to the issue so that other people
know that its underway.  Make note of when you hope to complete the task so we
know if the effort has gone stale.

Make your code changes and submit a Pull Request.

# No Futures
You are likely to need to use futures under the hood but the user level API that DShell exposes MUST not expose any futures.
Use waitForEx to absorb any futures.


# Exceptions and exit code
All exceptions throw MUST be derived from DShellException.

Invalid command line arguments MUST throw an exception that derives from  CommandLineException

exit codes are pure evil and they are the reason Exceptions were invented.

If any OS command is called and it returns a non-zero exit code then you MUST through an exception derived from DShellException.

# Global Settings
The Settings class is the correct place to store any global settings.

Note: 
* dshell uses strong mode and as such ALL code MUST be fully typed. 
* Use of dynamic is almost never acceptable.

# Things to check:
* Ensure that your code has been formatted using drtfmt.
* Ensure that you code has no warnings or errors with the exclusion of TODOs.
* Comment your code.
* Ensure that methods/functions are short and readable. Split your methods if they start getting a large.
* Include unit tests for your code.
* Ensure that your code doesn't break any existing unit tests.
* Use good function names and variables. Abbreviations are rarely acceptable.
* Be nice to your mother.
* 



