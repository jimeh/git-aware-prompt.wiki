A collection of usage tips.

After modifying the appropriate bash configuration file, you need to log out and back in again in order to see your changes applied.


*NB*: If you are editing .bash_profile you can use `source ~/.bash_profile` to see changes without having to log out. Alternatively you can use `exec $SHELL -l` to reload your shell (as a simple source ~/.bash_profile can have unintended consequences)