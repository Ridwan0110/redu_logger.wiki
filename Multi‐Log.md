***
> **Version of 'redu_logger.py' is <ins>1.0.5</ins> when writing this.**

<details>
<summary><strong>TL;DR - Multi-Log Overview</strong></summary>

# TL;DR - Multi-Log Overview

- Multi-Log allows logging to **multiple files across scripts** with a shared `launchID` to track a single app session.

## In the main script
- Set `is_main=True`
- Set `local_multi_log=True`

## In other scripts
- Just set `local_multi_log=True`  
  (Leave `is_main` unset — defaults to False)

## 📁 Folder structure tips
- Use `logs/script_name` as `local_log_path`
- Root directory must be named **`logs`**

## Example log filenames
```
script1_3_launchID-2.log
script2_3_launchID-2.log
```

All files sharing the same `launchID` belong to the same app session.
</details>

# Introduction

Multi-Log is a feature I added to this module for logging to multiple files locally. For example, you have multiple scripts that need logging. Now this simple module can log for all different scripts, but how would you organize them and track which logs are for a specific app session?

Now, by default, there is a tracking function that works automatically when you run your script. It tracks the number of times it ran. For example:

```
log_1.log
log_2.log
log_3.log
more...
```

But when you use Multi-Log, your logs also get another tracking with its naming. It's called `launchID`. This will help you to track which logs are for a specific app session. When using Multi-Log, your logs will be named like this:

```
file1_1_launchID-1.log
file2_1_launchID-1.log
more...
```

This will ensure that you have the same `launchID` across different files/scripts. This helps you with debugging and tracking which logs are of the same app session by matching the `launchID`. But you need to enable it properly, which we’ll learn below.

# Setting up Multi-Log

> Before setting up Multi-Log, you should get familiar with all the arguments of the [RemoteLogger class](https://github.com/Ridwan0110/redu_logger/wiki/Source-Code#class-remotelogger).

You will need to ensure these arguments are set up correctly when initializing the logger in your script.

On your main file/entry point of your application:

- `is_main` set to **True**.
- `local_multi_log` set to **True**.

On your other files/non-entry point of your application:

- `is_main` set to **False**. But you don't have to set it manually. it is **False** by default.
- `local_multi_log` set to **True**.

Your arguments are properly done. Now, you just have to ensure the structure of your path. This is how the structure should be:

```
application_root
|----script1.py
|----script2.py
|----logs
     |----script1 (directory)
          |----script1_1_launchID-1.log
          |----script1_2_launchID-2.log
          |----script1_3_launchID-3.log
          |----log_counter.txt
     |----script2 (directory)
          |----script2_1_launchID-1.log
          |----script2_2_launchID-3.log
          |----log_counter.txt
     |----launch_id.txt (this file contains the next `launchID` to use when the app launches)
```

Now this is how your folder structure should be. There has to be a root directory of your logs when using Multi-Log, and there should be subfolders of every script that uses redu_logger.py in the same application. The root directory of logs (where you save your logs) must be named **"logs"**, or else Multi-Log will not work. That's because the module automatically tries to find a parent directory named **"logs"** in the provided path for local logging when initializing the logger. 

Now, how can you ensure this folder structure? Here is a tip.

Let's look at this little code snippet:

~~~~
import redu_logger

# Initialize redu_logger
local_log_path = "logs/file1"  # This is the path where the module will log locally. You should include "logs" as the root directory and then a subfolder        
                               # I name the subfolder after the name of the script, but you can name it anything. But it has to be unique, so it does not 
                               # interfere with other scripts on the same application.

local_log_file_name = "file1"  # This is the file name, and it can be anything. " 'script1'_1_launchID-1.log " the part inside the single quotation are
                               # essentially is the file name you pass in the argument as a variable or directly.

logger = redu_logger.RemoteLogger(
    is_main=True,  # Since this is the main entry point of the application, "is_main" is set to True here. Otherwise, it has to be left out or set as
                   # False.
    local_logging=True,
    remote_logging=False,
    local_log_path=local_log_path,
    local_log_file_name=local_log_file_name,
    local_multi_log=True,  # This has to be set as True.
)
~~~~

Read the comments on the code snippet above to understand how you can maintain the folder structure.

If everything is done correctly, you should now have a working Multi-Log in your application. This is really easy to set up. Much easier than it looks in this wiki page.

## Common Mistakes When Setting Up Multi-Log

- 🚫 Setting `is_main=True` in more than one file.

- 🚫 Forgetting to include “logs” in the path (e.g., `"file1"` instead of `"logs/file1"`).

- 🚫 Forgetting to call `logger = ...` before logging.

# How does it work

Now I will not explain everything here. The source code is properly commented, and it should be pretty easy to understand the code. But here is a relevant part of the code from the source:

```
# Multi-Log Variables

        self.local_multi_log = local_multi_log
        if self.local_multi_log:
            self.launch_id_path = Utilities.generate_launch_id_path(self.local_log_path)
            self.launch_id_file = os.path.join(self.launch_id_path, "launch_id.txt")

            # Only the main instances should handle the launch ID file
            """
            Explanation of the code block: Programmatically assigns one launch ID to the main instance and reads it 
            for non-main instances and writes the next used launch ID to the file.
            """
            if self.is_main:
                try:  # Increment the launch ID for main instances
                    with open(self.launch_id_file, 'r+') as f:
                        self.launch_id = int(f.read() or '1')  # Use 1 if file is empty
                        f.seek(0)
                        f.write(str(self.launch_id + 1))
                        f.truncate()
                except FileNotFoundError:
                    with open(self.launch_id_file, 'w') as f:
                        self.launch_id = 1
                        f.write(str(self.launch_id + 1))
            else:
                try:  # Does not increment the launch ID for non-main instances
                    with open(self.launch_id_file, 'r') as f:
                        self.launch_id = int(f.read().strip() or '1')
                except FileNotFoundError:
                    self.launch_id = 1
```
[Source: RemoteLogger.__init__ Multi-Log logic](https://github.com/Ridwan0110/redu_logger/blob/redu-dev/redu_logger/redu_logger.py#L130-L158)

This code snippet is during the initialization or inside `__init__` of the `RemoteLogger` class. This is the main logic behind Multi-Log, and it's pretty basic and self-explanatory. Though you will have a better understanding if you read the source code.
