***

> **Version of 'redu_logger.py' is <ins>1.0.5</ins> when writing this.**

<details>
<summary><strong>TL;DR - Source Code Overview</strong></summary>

# TL;DR - Source Code Overview

- Source code is in the `redu_logger/redu_logger.py` file of this repository.  
- Contains two main classes:  
  - `Utilities`: internal helper methods for file and path handling  
  - `RemoteLogger`: main logger class for local and remote logging

- `RemoteLogger` features:  
  - Supports local and remote logging  
  - Multiple log levels: `info`, `warning`, `error`, `critical`, `debug`, `connection`  
  - Multi-Log support for coordinating logs across multiple scripts with shared session IDs (`launchID`)  
  - Customizable options like disabling print, log file names, paths, and extensions

- The code is clean, well-commented, and easy to understand.

</details>


# Source Code

The source code can be found on the [home page](https://github.com/Ridwan0110/redu_logger) of this repository. The source code is inside the folder called "redu_logger", and inside it, you will find a file called "redu_logger.py". That's the main module.

![where to find redu_logger py](https://github.com/user-attachments/assets/f3eb2988-24a7-41f1-835a-eb004041eb04)

I am not copy-pasting the full source code here to keep the page clean. You can open the source code in another tab.

# Understanding the Source Code

Now, let's understand the source code. The source code itself is commented well enough, and I tried to make the code as clean as possible. So, if you read the source code, you can understand everything from there. But let's explain more about it here.

There are two classes in the module.

- `Utilities`
- `RemoteLogger`

## class `Utilities`

The `Utilities` class is used internally. **So, you can't access it normally from another file since it is not inside the package __init__.py.** This class includes some functions which is used more than once inside the module. I kept all these functions inside a class to keep the code organised, which made them methods, even if they are static.

The methods are:

- `exists_path()`
- `exists_file()`
- `join_path_with_cwd()`
- `generate_launch_id_path()`

The names are pretty self-explanatory. But I'll explain them a bit more.

### Method`exists_path()`:

Arguments:

- `path`_**(type: Any, Positional Argument)**_ - A path to check

This method checks if the provided path exists. If the provided path does not exist, it creates a folder on the path. This method uses `Path` from `pathlib` to do these actions.

### Method `exists_file()`:

Arguments:

- `file_path`_**(type: Any, Positional Argument)**_ - A file to check. Needs a path to that file.

This method checks if the provided file exists. If the provided file does not exist, it creates the file. This method uses `Path` from `pathlib` to do these actions.

Expected Errors:

- `Exception` - Any exception. Prints the exception.

### Method `join_path_with_cwd()`:

Arguments:

- `*paths`_**(type: Any, Positional Argument)**_ - Any number of paths.

This method takes the provided path(s), joins them with the root directory, and returns the final path. This method uses `Path` from `pathlib` to do these actions.

### Method `generate_launch_id_path()`:

Arguments:

- `log_path`_**(type: Path, Positional Argument)**_ - The local path for logging.

This method is used for setting up Multi-Log when enabled. This method uses `log_path` to find the folder `logs` in its parent folders. If found, returns the path to the `logs` folder as _**"str"**_. If not found, returns the provided `log_path` as it is as a fallback as _**"str"**_.

***

## class `RemoteLogger`

The `RemoteLogger` class is the heart of this module. This is the main class that does all the logging, locally and remotely. Though it is named "RemoteLogger", it also logs locally. The story behind it is that I first created this class to log remotely, since the creation of this module was to log remotely, but later I added the functionality to log locally. Now, this class has a lot of arguments in its `__init__`.

Arguments:

- `local_logging`_**(type: bool, Positional Argument)**_ - If True, logs locally.
- `remote_logging`_**(type: bool, Positional Argument)**_ - If True, logs remotely.
- `is_main`_**(type: bool, Optional Argument)**_ - If true, this instance is the main instance. Default is False. Used for [Multi-Log](https://github.com/Ridwan0110/redu_logger/wiki/Multi%E2%80%90Log).
- `disable_print`_**(type: bool, Optional Argument)**_ - If True, disable printing locally. Default is False
- `server_url`_**(type: str, Optional Argument)**_ - URL of the server when logging remotely. Default is None
- `auth`_**(type: bool, Optional Argument)**_ - If True use HTTPBasicAuth to authenticate. Default is false.
- `username`_**(type: str, Optional Argument)**_ - Username for authentication if enabled. Default is None
- `password`_**(type: str, Optional Argument)**_ - Password for authentication if enabled. Default is None
- `local_log_file_name`_**(type: str, Optional Argument)**_ - Name of the local log file. Default is "logs".
- `local_log_path`_**(type: str, Optional Argument)**_ - Path to save the local log file. Default is "logs".
- `local_log_extension`_**(type: str, Optional Argument)**_ - Extension of the local log file. Default is "log".
- `local_multi_log`_**(type: bool, Optional Argument)**_ - If True, enable Multi-Log and log to multiple files. Default is False.

These arguments are used for configuring the logger on initialization/`__init__` of the `RemoteLogger`. After that, multiple methods are used to function properly.

The methods are:

- `_log_atexit()`
- `_log()`
- `info()`
- `warning()`
- `error()`
- `critical()`
- `debug()`
- `connection()`

Let's see what they do.

### Method `_log_atexit()`:

There are no arguments for this method

This method is an internal method. This method is executed when the logger is exiting. It logs that the logger is exiting. It helps with debugging to know when the logger exited, and if the exit message is not present, then the program most probably crashed.

### Method `_log`

Arguments:

- `level`_**(type: Any, Positional Argument)**_ - The log level to log at.
- `message`_**(type: Any, Positional Argument)**_ - The log message to log.

This is the main method that actually logs locally or remotely.

Raises Errors:

- `requests.exceptions.RequestException` - If there's an issue with the network connection or if the server can't be reached.

### Method `info`

Arguments:

- `message`_**(type: Any, Positional Argument)**_ - The log message to log in info level.
- `print_message`_**(type: bool, Positional Argument)**_ - Prints the message to the console if True. Default is False

This method is a level of log. This level is _**"info"**_.

### Method `warning`

Arguments:

- `message`_**(type: Any, Positional Argument)**_ - The log message to log in warning level.
- `print_message`_**(type: bool, Positional Argument)**_ - Prints the message to the console if True. Default is False

This method is a level of log. This level is _**"warning"**_.

### Method `error`

Arguments:

- `message`_**(type: Any, Positional Argument)**_ - The log message to log in error level.
- `print_message`_**(type: bool, Positional Argument)**_ - Prints the message to the console if True. Default is False

This method is a level of log. This level is _**"error"**_.

### Method `critical`

Arguments:

- `message`_**(type: Any, Positional Argument)**_ - The log message to log in critical level.
- `print_message`_**(type: bool, Positional Argument)**_ - Prints the message to the console if True. Default is False

This method is a level of log. This level is _**"critical"**_.

### Method `debug`

Arguments:

- `message`_**(type: Any, Positional Argument)**_ - The log message to log in debug level.
- `print_message`_**(type: bool, Positional Argument)**_ - Prints the message to the console if True. Default is False

This method is a level of log. This level is _**"debug"**_.

### Method `connection`

Arguments:

- `message`_**(type: Any, Positional Argument)**_ - The log message to log in connection level.
- `print_message`_**(type: bool, Positional Argument)**_ - Prints the message to the console if True. Default is False

This method is a level of log. This level is _**"connection"**_.

***

So this is the in-depth explanation of the source code of redu_logger. I hope this documentation is clear and helpful. I'm not a professional teacher, but I’ve done my best to explain everything as clearly as possible — and especially in a language that’s not my native one. Thank you for reading.