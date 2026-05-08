
## Git Configuration


### First Steps after installation

#### Your Identity

In order to use Git you need to set at least a name and email:
``` bash
$ git config --global user.name "<Your Display Name>"
$ git config --global user.email "<your email>"
```

The `user.name` defines the display name that will be used to mark your activities in logs and messages. You can set it in freestyle, but I recommended use your real name, for example, `Yevhen Yukhno`

The `user.email` Git will be used to register your commits. I recommend using only a real email address. Especially if you will be sending your commits to external repositories like GitHub or GitLab

Flags:
- The flag `--global` says Git to use these parameters by default for the current system user for all their Git activities. (then your configuration will be saved in your local project directory with the path `/etc/gitconfig` or in `[windows path]\system32\etc` for Windows)
- If you used the flag `--system`, then Git to use these parameters for all in the current operation system. You would need administrative or superuser privilege to make changes with this flag (then your configuration will be saved in your home directory with the path `~/.gitconfig` or `~/.config/git/config` depends your operation system)
- If you want to set another `user.name` and `user.email` for the current project, then you must use `git config` without flags. (Then your configuration will be saved in your local project directory with the path `.git/config`)

I recommend using `--global` and sometime redefining it in local project folders if needed

> Configuration hierarchy: `local -> user -> system` 
> thus, the configuration in the local directory has the highest priority. If the parameter is not specified in the local directory, Git will try to find its value at the user level of the system. If the required parameter is not specified at the user level, Git will look for it at the level of the entire operating system

#### Your Editor

You can configure the default text editor that will be used when Git needs you to type in a message. If not configured, Git uses your system’s default editor. 

If you want to use a different text editor, such a `Emacs`, you can do the following:
``` bash
$ git config --global core.editor emacs
```

or for `Notepad++` on Windows:
``` bash
> git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```


#### Your default branch name

By default Git will create a branch called _master_ when you create a new repository with `git init`. From Git version 2.28 onwards, you can set a different name for the initial branch. There are still many holy wars about the correct name for this root branch. But the latest trend is to call it `main`

To set _main_ as the default branch name do:
``` bash
$ git config --global init.defaultBranch main
```