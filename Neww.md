### Description
Creates a new window on the screen.

### Syntax
```
neww -option
```
### Options
* `-popup`: Creates a new popup window.
* `-full`: Creates a new fullscreen window.

<!-- ### Notes -->

> [!NOTE]
> * Only one fullscreen window can be open at any given time. Opening a new fullscreen window will close any other open window (fullscreen or popup).
> * Only one popup window can be open at any given time. Opening a new popup window will close any other open popup window.
> * However, it is possible to have one fullscreen window and one popup window open simultaneously.

### Examples

```
neww -popup
```
Opens a new popup window. If another popup window was already open, it will be closed.

---

```
neww -full
```
Opens a new fullscreen window. If any other window (popup or fullscreen) was already open, it will be closed.

---
```
neww -full
neww -popup
```
Opens a fullscreen window. With a fullscreen window open, this will open a new popup window.

---
```
neww -popup
neww -full
```
This will close the popup window and open a new fullscreen window.

---
```
neww -popup
neww -popup
```
This will close the first popup window and open a new one.

---
```
neww -popup
ncat
```
This will create a popup window with a Cat Clicker inside it.