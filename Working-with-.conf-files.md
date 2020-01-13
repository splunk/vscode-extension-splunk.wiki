This extension introduces several useful features for working with Splunk Enterprise .conf files.

## Stanza Completion
To enable stanza code-completion, simply create or open a Splunk Enterprise .conf file (like inputs.conf for example).  When you type a `[` character, all valid stanza for the current text file will be displayed.

[[images/stanza.gif]]

## Setting Completion
To enable setting code-completion, start typing text on a line under a stanza or press `ctrl` + `spacebar` to display available settings for the current stanza.  Documentation about these settings will also be displayed.

[[images/setting.gif]]

## Stanza Folding
When working with long files, stanzas can be collapsed for easier viewing.  To collapse/expand all stanza, use the following shortcuts:

Fold All:

* Windows: <kbd>Ctrl</kbd> + <kbd>k</kbd> + <kbd>0</kbd>
* Mac: <kbd>⌘</kbd> + <kbd>k</kbd> + <kbd>0</kbd>

Unfold All:

* Windows: <kbd>Ctrl</kbd> + <kbd>k</kbd> + <kbd>j</kbd>
* Mac: <kbd>⌘</kbd> + <kbd>k</kbd> + <kbd>j</kbd>

[[images/folding.gif]]

## Linting
[Linting](https://en.wikipedia.org/wiki/Lint_%28software%29) is the process of running a program that will analyze code for potential errors.  This extension compares stanzas and settings to the spec files to call attention to potential errors.

[[images/lint.gif]]

