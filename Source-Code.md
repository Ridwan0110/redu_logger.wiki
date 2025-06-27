***

> **Version of 'redu_logger.py' is <ins>1.0.5</ins> when writing this.**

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

The `Utilities` class is used internally. This class includes some functions which is used more than once inside the module. I kept all these functions inside a class to keep the code organised.

The functions are:

- `exists_path()`
- `exists_file()`
- `join_path_with_cwd()`
- `generate_launch_id_path()`

The names are pretty self-explanatory. But I'll explain them a bit more.

### function `exists_path()`:

Arguments:

- `path`_**(type: Any, Positional Argument)**_ - A path to check

This function checks if the provided path exists. If the provided path does not exist, it creates the Path. This function uses `Path` from `pathlib` to do these actions.

### function `exists_file()`:

Arguments:

- `file_path`_**(type: Any, Positional Argument)**_ - A file to check. Needs a path to that file.

This function checks if the provided file exists. If the provided file does not exist, it creates the file. This function uses `Path` from `pathlib` to do these actions.

Expected Errors:

- `Exception` - Any exception. Prints the exception.

### function `join_path_with_cwd()`:

Arguments:

- `*paths`_**(type: Any, Positional Argument)**_ - Any number of paths.

This function takes the provided path(s), joins them with the root directory, and returns the final path. This function uses `Path` from `pathlib` to do these actions.

### function `generate_launch_id_path()`:

Arguments:

- `log_path`_**(type: Path, Positional Argument)**_

This function is used for setting up Multi-Log when enabled. `log_path` is the local path for logging. This function uses `log_path` to find the folder `logs` in its parent folders. If found, returns the path to the `logs` folder as _**"str"**_. If not found, returns the provided `log_path` as it is as a fallback as _**"str"**_.
