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
Space = SPC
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
M-x toggle-read-only => save read only files (owner only)
C-u <num> <command> => run "command" "num" times
C-h b => show all key bindings associated to the current mode
C-u M-! <shell command> => run shell command and paste the output into current buffer
C-x SPC => rectangle mark mode
C-x r space X => point-to-register -> Save point to register X.
C-x r s X => copy-to-register -> Save the region to register X.
C-x r r X => copy-rectangle-to-register -> Save the selected rectangle to register X.
C-x r j X => jump-to-register -> Move point to the location given in register X.
C-x r i X => insert-register -> Insert the contents of register X at point.
C-x C-l => downcase-region
C-x C-u => upcase-region
```


### Emacs functions
```
M-x insert-file => insert file into current buffer
M-x ispell-change-dictionary => changes the dictionary for spellchecking
M-x ispell-buffer => check the current buffer 
M-x downcase-region => convert region to lower case
M-x upcase-region => convert region to upper case

```

### Minor modes
```
rectangle-mark-mode => show rectangles
describe-mode => show help page for current mode
apropos-command => search for a command
alig-regex => align marked lines to regex
find-grep-dired => find pattern in file in the current dired dir
goto-line => go to line number
load-file => reload .emacs
delete-selection-mode => replace region on paste
ediff-files => diff on files
linum-mode => display line numbers in the left margin
auto-fill-mode => automatic line breaking
```

### Mode: svn-*
http://www.gusdb.org/wiki/index.php/SubversionInEmacs
```
svn-status mode in which the following keys are defined:
g     - svn-status-update:               run 'svn status -v'
C-u g - svn-status-update:               run 'svn status -vu'
=     - svn-status-show-svn-diff         run 'svn diff'
l     - svn-status-show-svn-log          run 'svn log'
i     - svn-status-info                  run 'svn info'
r     - svn-status-revert                run 'svn revert'
V     - svn-status-resolved              run 'svn resolved'
U     - svn-status-update-cmd            run 'svn update'
c     - svn-status-commit-file           run 'svn commit'
a     - svn-status-add-file              run 'svn add --non-recursive'
A     - svn-status-add-file-recursively  run 'svn add'
+     - svn-status-make-directory        run 'svn mkdir'
```

### Mode: buffer-menu
```
C-k => Mark that buffer to be deleted and move down
x => Delete or save marked buffers
```

### Installed packages:
* svn: ```M-x package-install RET psvn RET```
* puppet ```M-x package-install RET puppet-mode RET```
* tex-smart-umlauts ```M-x package-install RET tex-smart-umlauts RET```
* solarized-theme ```M-x package-install RET solarized-theme RET```

### .emacs.d/init.el
```
(custom-set-variables
 ;; custom-set-variables was added by Custom.
 ;; If you edit it by hand, you could mess it up, so be careful.
 ;; Your init file should contain only one such instance.
 ;; If there is more than one, they won't work right.
 '(auto-save-default nil)
 '(column-number-mode t)
 '(custom-safe-themes (quote ("d677ef584c6dfc0697901a44b885cc18e206f05114c8a3b7fde674fce6180879" "9dae95cdbed1505d45322ef8b5aa90ccb6cb59e0ff26fef0b8f411dfc416c552" "8aebf25556399b58091e533e455dd50a6a9cba958cc4ebb0aab175863c25b9a4" default)))
 '(display-time nil)
 '(history-length t)
 '(inhibit-startup-screen t)
 '(line-number-mode t)
 '(linum-mode nil)
 '(make-backup-files nil)
 '(show-trailing-whitespace t)
 '(display-time-mode t)
 '(tool-bar-mode nil nil (tool-bar)))

(setq initial-frame-alist
 '((width . 128) (height . 32)))

;highlight matching braces
;http://emacs-fu.blogspot.de/2009/01/balancing-your-parentheses.html 
(setq show-paren-delay 0)           ; how long to wait?
(show-paren-mode t)                 ; turn paren-mode on
(setq show-paren-style 'expression) ; alternatives are 'parenthesis' and 'mixed'
(set-face-background 'show-paren-match-face "#aaaaaa")
(set-face-attribute 'show-paren-match-face nil
        :weight 'bold :underline nil :overline nil :slant 'normal)
(set-face-foreground 'show-paren-mismatch-face "red")
(set-face-attribute 'show-paren-mismatch-face nil
                    :weight 'bold :underline t :overline nil :slant 'normal)

(require 'package)
(add-to-list 'package-archives '("melpa" . "http://melpa.org/packages/") t)
;(when (< emacs-major-version 24)
;  ;; For important compatibility libraries like cl-lib
;  (add-to-list 'package-archives '("gnu" . "http://elpa.gnu.org/packages/")))
(package-initialize)

;; load theme solarized dark
(load-theme 'solarized-dark t)

(switch-to-buffer "temp")
;(load-file "~/.emacs.d/psvn.el")

;; installed packacges
;; revive -> save window configuration
;; puppet-mode -> puppet support
;; groovy-mode -> groovy support
;; solarized-theme -> solarized-theme
;; offlineimap -> run offlineimap from emacs
;;
(custom-set-faces
 ;; custom-set-faces was added by Custom.
 ;; If you edit it by hand, you could mess it up, so be careful.
 ;; Your init file should contain only one such instance.
 ;; If there is more than one, they won't work right.
 )
```