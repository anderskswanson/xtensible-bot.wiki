### Requirements:


#### Bot modules
By adhering to a simple contract, modules may be statically loaded into the bot.
A module should expose a specific api, and should provide readable string representations of its output functions. 
Compatible modules shall provide, in addition to their name, a dictionary of functions and their required parameters.

##### Module Contract 
- contain a file named `module.exports.py` in the root directory of the module. This file shall contain the wrapper functions that represent the modules API as callable from the chat client.  
- place the module in the `modules` directory or use the `load-module` command to integrate the module into the bot.

#### Executing module code
From a discord client, module code shall be executable by invoking the xtensible-bot:

`!xten <module name> <function name> <arguments...>`

#### xtensible-bot
The bot itself shall provide minimal functionality:

- Ability to run on a parameterized discord server.
- Statically read modules from the `modules` directory.
- Provide a base API for describing, loading, and executing module code.
- Provide additional APIs as needed for bot functionality. The bot code itself shall remain as basic as possible, delegating execution to module code. 
- Incoming, valid commands shall be produced to a synchronized queue consumed by a worker pool of module runners. 

#### Deployment
- The bot shall run in a Docker container that wraps all dependencies
- The application container shall be deployable to AWS via a Terraform script / Cloudformation, with a `deploy.sh` shell script as an entry point to invoke the deployment process.

#### Testing / CI
- Integrate repo with CI server.
- Automate tests and report code cov, require minimum coverage on PR.  
