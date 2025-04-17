### Description:
Creates a new cat object within the current context (likely a window). This cat object has an associated score variable that is automatically displayed and increments when the cat is clicked.

### Syntax:
```
ncat
```

### Notes:

* The cat object has a variable named `#cpts` (cat points) which stores the current score.
* The score is automatically displayed within the window where the cat is created and updates on each click.

### Example:

`neww -popup;` `ncat` - This would create a clickable cat in a popup window with its score displayed.