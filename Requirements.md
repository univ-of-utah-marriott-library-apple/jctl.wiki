### Tested Operating Systems

The `jctl` module has been tested on macOS 10.14, macOS 10.15, macOS 11, and CentOS 7.

## Requirements

This is a Python 3 utility that depends on [python-jamf](https://github.com/univ-of-utah-marriott-library-apple/python-jamf). You can not use this utility without `python-jamf` installed first.

Please make sure you that you have meet these requirments by running the following commands.

```bash
python3
```

```python
import jamf
```

## Installation

Change the directory you would like it located in.

```bash
git clone https://github.com/univ-of-utah-marriott-library-apple/jctl.git
```

In the past, Apple has always pre-installed Python 2 with macOS. And still did come with the release of macOS 10.15 Catalina, but with the announcement of macOS Catalina, Apple also announced that in a “future version of macOS” there will be no pre-installed version of python. Currently, macOS does not include python3 and has never had it pre-installed by Apple.

You can get python3 with [Anaconda](https://www.anaconda.com/) or [Homebrew](https://brew.sh/).

```bash
brew install python3
```

```bash
python3
```

```python
import jamf
```

macOS does not include python3. You can get python3 with [Anaconda](https://www.anaconda.com/) or [Homerew](https://brew.sh/). For example, this is how you install python3 with Homebrew.

```bash
brew install python3
```

## Installation

Change the directory you would like it located in.

```bash
git clone https://github.com/univ-of-utah-marriott-library-apple/jctl.git
```

As you can see, we don't really have an install script yet...

## patch.py

This tool so far

### Getting Help

```bash
patch.py --help
patch.py list --help
patch.py upload --help
patch.py remove --help
patch.py info --help
patch.py update --help
```

### List all Patch Management Title Names

```bash
patch.py list
```

### List all uploaded packages

```bash
patch.py list --pkgs
```

### List all versions (and associated packages)

```bash
patch.py list --versions <Name of Patch Management Title>
patch.py list --patches <Name of Patch Management Title>
```

### Modify Patch settings

The following requires the user to have Jamf Admin Privileges

```
patch.py info /PATH/TO/PACKAGE
patch.py upload /PATH/TO/PACKAGE
patch.py remove <PACKAGE NAME>
```

## Other scripts

The following scripts are preliminary scripts to update polcies en masse. Because they are still 0.1, we aren't making docs yet. But here they are if you want to check them out.

* policy_categories.py, allows you to change all policy categories at once
* policy_packages.py, allows you to change all policy packages at once

Please see the headers of these scripts for instructions. They aren't exactly normal scripts. This is still 0.1.

## Contributers

- Sam Forester
- James Reynolds
- Topher Nadauld
- Richard Glaser
- Tony Williams
