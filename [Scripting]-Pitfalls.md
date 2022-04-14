This page is a work in progress and by no means complete.

# EnforceScript bugs

(to be added)

# Game quirks

`GetGame().IsClient()` returns false on client during load, use `!GetGame().IsDedicatedServer()` instead.

`GetGame().IsServer()` returns true on client during load, use `GetGame().IsDedicatedServer()` instead (unless you want to support offline/singleplayer mode as well).

Empty #ifdef/#ifndef blocks can hard crash the game. This is also true if the only contents are comments.

```c
#ifdef FOO
// Game will crash
#endif
```