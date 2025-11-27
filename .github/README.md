# tmux Fork - Always Absorb DA Responses

This is a fork of tmux 3.6 with modifications to prevent ghost characters caused by duplicate Device Attributes (DA) responses.

## Problem

When OpenSSH receives a resize signal, it can duplicate DA responses. The standard tmux behavior is:

1. First DA response arrives → processed normally, flag set (TTY_HAVEDA/TTY_HAVEDA2/TTY_HAVEXDA)
2. Second (duplicate) DA response arrives → discarded because flag is already set
3. **Problem:** Discarding means returning -1, which tells tmux "this is not a DA response, don't consume from buffer"
4. The unconsumed DA escape sequence leaks through to the terminal as ghost characters

## Solution

This fork modifies tmux to **always absorb DA responses from the input buffer**, even if they are duplicates. This prevents the escape sequences from leaking through as ghost characters in the terminal prompt.

## Changes Made

Modified file: `tty-keys.c`

Commented out the duplicate detection checks in three functions:

1. **`tty_keys_device_attributes()` (line 1421-1422)**
   - Primary DA response handler
   - Removed check: `if (tty->flags & TTY_HAVEDA) return (-1);`

2. **`tty_keys_device_attributes2()` (line 1506-1507)**
   - Secondary DA response handler
   - Removed check: `if (tty->flags & TTY_HAVEDA2) return (-1);`

3. **`tty_keys_extended_device_attributes()` (line 1587-1588)**
   - Extended DA response handler
   - Removed check: `if (tty->flags & TTY_HAVEXDA) return (-1);`

Now all DA responses (including duplicates) are properly consumed from the input buffer, preventing ghost characters.

## Building

```bash
$ ./configure && make
$ sudo make install
```

## Original tmux

This fork is based on tmux 3.6. For the original tmux project, visit:
https://github.com/tmux/tmux

## License

Same as original tmux. See COPYING file for details.
