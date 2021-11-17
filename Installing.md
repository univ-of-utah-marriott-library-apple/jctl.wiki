## Tested Operating Systems

The `jctl` module has been tested on macOS 10.14, macOS 10.15, macOS 11, and CentOS 7.

## Quick Start

Install globally

 - Install Module & Requirements: `sudo pip3 install jctl`
 - On your Jamf Pro server create a Jamf Pro API User
 - Config: `conf-python-jamf`
 - Enter hostname, username, and password
 - Test: `conf-python-jamf -t`

Install for the current user

 - Install Module & Requirements: `pip3 install jctl --user`
 - On your Jamf Pro server create a Jamf Pro API User
 - Config: `~/Library/Python/3.8/bin/conf-python-jamf`
 - Enter hostname, username, and password
 - Test: `~/Library/Python/3.8/bin/conf-python-jamf -t`

For more details on the steps see below...

## Requirements

[Jamf Pro](https://www.jamf.com/) is a commercial product. This project interacts with Jamf Pro and there's not much use for it without Jamf Pro.

Python3. This project has not been tested with Python 2.7 that comes with macOS. You must install Python3 and make sure it works.

```bash
python3
pip3 --version
```

## Installation

In the past, Apple has always pre-installed Python 2 with macOS. And still did come with the release of macOS 10.15 Catalina, but with the announcement of macOS Catalina, Apple also announced that in a “future version of macOS” there will be no pre-installed version of python. Currently, macOS does not include python3 and has never had it pre-installed by Apple.

You can get python3 with [Anaconda](https://www.anaconda.com/) or [Homebrew](https://brew.sh/).

```bash
brew install python3
```

```bash
python3
```

Change the directory you would like it located in.

### Install Globally Using pip

To install `jctl` globally:

```bash
sudo pip3 install jctl
```
For example...

```bash
$ sudo pip3 install jctl
Collecting jctl
  Downloading jctl-1.1.11-py3-none-any.whl (17 kB)
Collecting python-jamf>=0.6.9
  Downloading python_jamf-0.6.9-py3-none-any.whl (118 kB)
     |████████████████████████████████| 118 kB 1.5 MB/s
Requirement already satisfied: keyring>=23.0.0 in /usr/local/lib/python3.10/site-packages (from python-jamf>=0.6.9->jctl) (23.2.1)
Requirement already satisfied: requests>=2.24.0 in /usr/local/lib/python3.10/site-packages (from python-jamf>=0.6.9->jctl) (2.24.0)
Requirement already satisfied: SecretStorage>=3.2 in /usr/local/lib/python3.10/site-packages (from keyring>=23.0.0->python-jamf>=0.6.9->jctl) (3.3.1)
Requirement already satisfied: importlib-metadata>=3.6 in /usr/local/lib/python3.10/site-packages (from keyring>=23.0.0->python-jamf>=0.6.9->jctl) (4.8.1)
Requirement already satisfied: jeepney>=0.4.2 in /usr/local/lib/python3.10/site-packages (from keyring>=23.0.0->python-jamf>=0.6.9->jctl) (0.7.1)
Requirement already satisfied: zipp>=0.5 in /usr/local/lib/python3.10/site-packages (from importlib-metadata>=3.6->keyring>=23.0.0->python-jamf>=0.6.9->jctl) (3.6.0)
Requirement already satisfied: certifi>=2017.4.17 in /usr/local/lib/python3.10/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (2021.10.8)
Requirement already satisfied: idna<3,>=2.5 in /usr/local/lib/python3.10/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (2.10)
Requirement already satisfied: chardet<4,>=3.0.2 in /usr/local/lib/python3.10/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (3.0.4)
Requirement already satisfied: urllib3!=1.25.0,!=1.25.1,<1.26,>=1.21.1 in /usr/local/lib/python3.10/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (1.25.11)
Requirement already satisfied: cryptography>=2.0 in /usr/local/lib/python3.10/site-packages (from SecretStorage>=3.2->keyring>=23.0.0->python-jamf>=0.6.9->jctl) (35.0.0)
Requirement already satisfied: cffi>=1.12 in /usr/local/lib/python3.10/site-packages (from cryptography>=2.0->SecretStorage>=3.2->keyring>=23.0.0->python-jamf>=0.6.9->jctl) (1.15.0)
Requirement already satisfied: pycparser in /usr/local/lib/python3.10/site-packages (from cffi>=1.12->cryptography>=2.0->SecretStorage>=3.2->keyring>=23.0.0->python-jamf>=0.6.9->jctl) (2.20)
Installing collected packages: python-jamf, jctl
Successfully installed jctl-1.1.11 python-jamf-0.6.9
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager. It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv
WARNING: You are using pip version 21.2.4; however, version 21.3 is available.
You should consider upgrading via the '/usr/local/bin/python -m pip install --upgrade pip' command.

```

### Install for Current User using pip

To install it locally for the current user:

```bash
pip3 install jctl --user
```

For example...

```bash
$ pip3 install jctl --user
Requirement already satisfied: jctl in /Users/USERNAME/.local/lib/python3.8/site-packages (1.1.11)
Requirement already satisfied: python-jamf>=0.6.9 in /Users/USERNAME/.local/lib/python3.8/site-packages (from jctl) (0.6.9)
Requirement already satisfied: keyring>=23.0.0 in /Users/USERNAME/.local/lib/python3.8/site-packages (from python-jamf>=0.6.9->jctl) (23.2.1)
Requirement already satisfied: requests>=2.24.0 in /opt/anaconda3/lib/python3.8/site-packages (from python-jamf>=0.6.9->jctl) (2.25.1)
Requirement already satisfied: importlib-metadata>=3.6 in /opt/anaconda3/lib/python3.8/site-packages (from keyring>=23.0.0->python-jamf>=0.6.9->jctl) (3.10.0)
Requirement already satisfied: zipp>=0.5 in /opt/anaconda3/lib/python3.8/site-packages (from importlib-metadata>=3.6->keyring>=23.0.0->python-jamf>=0.6.9->jctl) (3.4.1)
Requirement already satisfied: certifi>=2017.4.17 in /opt/anaconda3/lib/python3.8/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (2020.12.5)
Requirement already satisfied: chardet<5,>=3.0.2 in /opt/anaconda3/lib/python3.8/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (4.0.0)
Requirement already satisfied: idna<3,>=2.5 in /opt/anaconda3/lib/python3.8/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (2.10)
Requirement already satisfied: urllib3<1.27,>=1.21.1 in /opt/anaconda3/lib/python3.8/site-packages (from requests>=2.24.0->python-jamf>=0.6.9->jctl) (1.26.4)
```

## Uninstall

### Package Installer for Python

Uninstalling `jctl` is easy if you installed it via `pip`. `pip` is the **P**ackage **I**nstaller for **P**ython.

To uninstall `jctl` run the following command:

```bash
pip3 uninstall jctl
```

`pip` will ask you if you want to remove the repositories.

```bash
% pip3 uninstall jctl
Found existing installation: jctl 1.1.11
Uninstalling jctl-1.1.11:
  Would remove:
    /usr/local/bin/conf-python-jamf
    /usr/local/bin/jctl
    /usr/local/bin/patch.py
    /usr/local/bin/pkgctl
    /usr/local/bin/setconfig.py
    /usr/local/lib/python3.10/site-packages/jctl-1.1.11.dist-info/*
Proceed (Y/n)? Y
  Successfully uninstalled jctl-1.1.11
```
