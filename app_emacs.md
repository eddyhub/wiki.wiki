# Emacs

### Tutorials
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs1/index.html
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs2/index.html
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs3/index.html
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs4/index.html
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs5/index.html
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs6/index.html
* http://www.ibm.com/developerworks/aix/tutorials/au-emacs7/index.html

### emacs as a daemon

start daemon: ```emacs --daemon```

connect with a client (and create a frame): ```emacsclient -c```

### Cheat sheet
```
CTRL = C
ALT = M
```
```
C-x 0 => delete selected window
C-x 1 => delete other windows
C-x 2 => vertical split
C-x 3 => horizontal split
C-x h => mark all
C-x i => insert file
M-f => forward word
M-b => backword word
C-u <num> <command> => run "command" "num" times
C-h b => show all key bindings associated to the current mode
```
### Modes

```
cua-mode => show only rectangle
describe-mode => show help page for current mode
apropos-command => search for a command
alig-regex => align marked lines to regex
find-grep-dired => find pattern in file in the current dired dir
goto-line => go to line number
load-file => reload .emacs
delete-selection-mode => replace region on paste
ediff-files => diff on files
linum-mode => display line numbers in the left margin
```

### Mode: buffer-menu
```
C-k => Mark that buffer to be deleted and move down
x => Delete or save marked buffers
```