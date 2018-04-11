Plugins are scripts that will be ran by Gitdo with different arguments, at different stages.
The current required functions of a plugin are:
* [setup](#setup)
* [getid](#get-id)
* [create](#create)
* [done](#done)

*For this document, Gitdo's home folder, `%AppData%\Gitdo\` for windows and  `~/.gitdo` for macOS and Linux, will be noted as `$GITDO`.*

*An example plugin that is bundled with Gitdo can be [found here.](https://github.com/nebloc/Trello-GitdoPlugin)*


They can be written in any language, such as Python 2/3, bash, Javascript, etc., and are currently invoked by calling an interpreter on the local machine. Therefore, if if you build a plugin in Python 3, the user's system must have a Python 3 interpreter, i.e.  running the command `python -V` or `python3 -V` results in an output of version 3.x.


# Setup
This function is ran when `gitdo init` is called. Gitdo will add a directory for the plugin to store project specific files and configuration,  `.git/gitdo/plugins/plugin-name`, and then run `<interpreter> `.
[Example function.](https://github.com/nebloc/Trello-GitdoPlugin/blob/master/setup)

Gitdo will **always** run functions with this directory as the current path. This is so that a plugin can save and load configuration files specific to each project.

The setup command is given Gitdo's Stdin, Stderr and Stdout and so can ask for user input.

The function should ask the user for any information it will need to complete the other functions. It is also a good idea to use this function to verify that the interpreter is correct for your plugin.

# Get ID
This function is ran as a `git commit` is being processed. As Gitdo finds comments that are the correct format to be a task, it passes a string of a json task as the first argument.
```
{
  "task_name":  string,
  "file_name":  string,
  "file_line":  number,
  "author":     string,
  "hash":       nil,
  "branch":     nil,
}
```

The goal of this function is to provide a unique ID for Gitdo to add back in to the code, as well as pass to the other plugin functions to act upon. [Example function.](https://github.com/nebloc/Trello-GitdoPlugin/blob/master/getid)

The argument can then be converted to JSON in the script (i.e. `json.loads(sys.argv[1])` in Python 3), to be used to give more information to the task manager. This is because in Trello, there is no way of reserving an ID, and so instead, a task is added to Trello as closed (archived), and if a user finds the card, we can give them a little bit of help as to why it is there with the `task_name`, `author`, `file_line` and `file_name`.

This function should **only** print to Stdout the id of the card, unless it is exiting with a non 0 status. If non 0 exit status, the output from the function is given to the user, and a warning that the comment could not be added. It will **not** stop others from being passed to the function or the commit itself.
