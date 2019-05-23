### Requirements:


#### Bot modules
By adhering to a simple contract, modules may be statically loaded into the bot.
A module should expose a specific api, and should provide readable string representations of its output functions. 
Compatible modules shall provide, in addition to their name, a dictionary of functions and their required parameters.

#### Executing module code
From a discord client, module code shall be executable by invoking the xtensible-bot:

`!xten <module name> <function name> <arguments...>`

#### xtensible-bot
The bot itself shall provide minimal functionality:

- Ability to run on a parameterized discord server
- Statically read modules from the `modules` directory
- Execute module code

#### Deployment
- The bot shall run in a Docker container that wraps all dependencies
- The application container shall be deployable to AWS via a terraform script, with a `deploy.sh` shell script as an entry point to invoke the deployment process. 
