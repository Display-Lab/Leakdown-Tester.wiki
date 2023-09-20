# Setting up Environment Variables
Env Var declaration is OS dependent, and can be tricky, so detailed instructions are below for the novice to command line tools and using shells. 

## Windows
- Use this to set a temporary env var in this command prompt instance only:
```shell
set VARNAME="content"
```
<br>

### Persistent settings
- With admin privileges, you can set a **persistent** env var:
```shell
setx VARNAME "content"
```
Verify the changes took, which might require reloading your command prompt. Check with the following:
```shell
echo $ENV:VARNAME
```
Verify that it reads back correctly.  

<br>

---
## Mac/Linux Users
Mac users, you can do pretty much the same thing by a different method:
```bash
export VARNAME=content
```  
<br>

### Persistent settings
Making the env var persist within a MacOS environment requires some slight changes to the config of your shell, which should be somewhere like `/bin/bash`.
Use:
```bash
echo $SHELL
```
Then we edit the profile of your terminal of choice (generally zsh or bash, directions below are for bash):
```zsh
nano ~/.bash_profile
export export VARNAME=/content/you/want
```
Then reload your console, you can use a console prompt for that:
 ```bash
 source ~/.bash_profile
```
Whatever works for you!