# Script Explanations
This repository contains various shell scripts, each designed for specific tasks. Below you'll find explanations and usage instructions for each script included.

## Table of Contents
1. [utils](#utils)
1. [timer](#timer)
1. [maimpick](#maimpick)

***

## [utils](#table-of-contents)
### Overview
This utility script provides common functions that can be sourced into other scripts to enhance maintainability and reduce redundancy. Below is an explanation of the purpose and usage of each function included in this script.

## Available functions:
1. [prompt](#prompt-function)
1. [notify](#notify-function)
1. [getpass](#getpass-function)
1. [getfilename](#getfilename-function)
1. [wait](#wait-function)

***
### `prompt` function
The prompt function provides a way to prompt the user for input using either fzf in a terminal or dmenu in a graphical environment. It ensures that the script can ask for user input in different environments (headless or with a graphical display).

#### Usage
```sh
prompt [title] [optional list]
```

#### Parameters:
* `$1`: The prompt message to display.
* `$2`: Optional. The list of entries to be shown for the picking.

#### Behavior:
   If the script is running in a terminal-only environment (no graphical display), it uses `fzf`.
   
   If a graphical environment is detected, it uses `dmenu` for the prompt.
    
   The function handles the special case where a terminal prompt is requested even in a graphical environment via the USE_TERM variable.

#### Custom `fzf` keybinds:
* `enter`: Submit text in case when list is not provided and prompt is used to pick up text instead list selection
* `ctrl + j`: This shortcut will submit the entered text even if the list is set. `ctrl + j` is used because my terminal outputs that when pressing `shift + enter` which is impossible shortcut for some terminal apps

#### Example
```sh
prompt 'Destination:' $'Clipboard\nFile\nBoth'
```

***
### `notify` function

The notify function sends notifications to the user. It uses notify-send in a graphical environment and falls back to a simple printf in a terminal-only environment.

#### Usage
```sh
notify [title] [message]
```

***
### `getpass` function
The `getpass` securely prompts the user for a password or other sensitive input, hiding the input as it is typed.

Usage
```sh
getpass [message]
```
#### Parameters:
* `$1`: The prompt message to display.

#### Behavior:
In a terminal-only environment, it uses read -s to hide the input while typing.

In a graphical environment, it uses dmenu with **password mode patched in**. 

#### Example
```sh
password=$(getpass "Enter your password: ")
```

***
### `getfilename` function
The `getfilename` generates a unique filename in a specified directory, avoiding name collisions by appending a number if the filename already exists.

#### Usage
```sh
getfilename [desired file name] [path for the file]
```

#### Parameters:
* `$1`: The desired filename.
* `$2`: The directory in which to check for existing filenames.

#### Behavior:
If a file with the same name already exists, it increments a number at the end of the filename until a unique name is found.

If the filename begins with a dot (hidden file), the function preserves this.

#### Example
```sh
unique_filename=$(getfilename "example.txt" "/path/to/dir/")
```

***
### `wait` function
The `wait` repeatedly attempts to execute a command until it succeeds or a maximum number of attempts is reached. It is useful for waiting for certain conditions to be met, such as when a network connection is established after manipulating it.

#### Usage
```sh
wait [command]
```

#### Parameters:
* `$1`: The command to execute

#### Behavior:
The function tries to execute the command up to 20 times, with a 0.5-second delay between attempts.

If the command succeeds, the function exits the loop early.

#### Example
```sh
wait "ping -c 1 8.8.8.8 -W 1 > /dev/null"
```

## [timer](#table-of-contents)
### Overview
The Timer Script allows users to set a countdown timer or specify an absolute end time. Upon completion, the script will print a message and send a system notification with "critical" urgency.

### Usage
```sh
timer [time]
```
### Accepted Input Formats

The script accepts the following input formats:

1. **HH:MM:SS** format

    Example: `01:30:00`

    Sets a countdown timer for 1 hour, 30 minutes, and 0 seconds.
2. Seconds (Numeric Value)

    Example: `3600`

    Sets a countdown timer for the specified number of seconds (e.g., 3600 seconds equals 1 hour).

    Handles up to 86400 seconds (24 hours).
3. Absolute Timestamp (Unix Epoch Time)

    Example: `1700000000`
    Sets the timer to end at a specific Unix timestamp. If the timestamp is in the past, the timer will immediately finish.

## [maimpick](#table-of-contents)
### Overview
This script simplifies the process of taking screenshots by providing an interactive interface for selecting the capture type and destination. It supports multiple monitors, window selection, and delayed captures with a timer. The screenshots can be saved to a default directory, copied to the clipboard, or both. The script uses `import` command from ImageMagick and `selx` command from https://codeberg.org/NRK/selx

### Usage
```sh
maimpick [arguments]
```
### Accepted arguments
* `-a`: Automatically capture the active window and save the screenshot to a file
