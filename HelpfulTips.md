#### Heads Up / Helpful Tips for this Lab

1. Ignore Warnings that are displayed.
    Sometimes many warnings are printed on the cloud shell regarding many technical aspects of various cloud components.
    These do not affect the progress in the lab, but may contain helpful info about anything unexpected or new in the software / services.

2. Look out for and pay heed to any Errors shown on the cloud shell (command line console)
    Check the statements that are printed after executing each command on cloud shell. If you see any Error in the these statements (usually, the word Error highlighted in bold red), then please pause to understand why the error happened (example Error could be due to a previous statement was wrong or missing). Try executing the command that printed the error again, if you are unable to resolve it yourself, PLEASE do call for help as mentors are available to assist you.

    **Reminder**: Any error that is ignored in any step may lead to unexpected results in later steps and will cause you to loose your precious time and progress! So please pay attention and ask your mentors for help as soon as you encounter any unexpected error.
3. **IMPORTANT**: For this Lab, please ensure you have set the compute zone at the start of the lab using the command: 
    gcloud config set compute/zone us-central1-f
    Otherwise you will get an Error in first step!

4. If you are not familiar with text editors available on Unix platforms (and Cloud Shell) we encourage you use *nano* as it is the easiest to work with and the commands are always displayed for easy reference (bottom of the editor)

#### Helpful sys admin commands for this Lab:

1. Print the value of an Environment variable
Note: The environment variable must already exist or have been set else will return nothing.
```
echo $<name_of_environment_variable>
```

2. Prepend a filepath to the PATH environment variable:
```
export PATH=<file_path>:$PATH
```

3. Print the current working directory.
Tip: Use it to refer to a desired file path relative to the directory you are currently in.
```
$PWD
```