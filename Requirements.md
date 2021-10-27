### Tested Operating Systems

The `jctl` module has been tested on macOS 10.14, macOS 10.15, macOS 11, and CentOS 7.

<a name="QuickStart"></a>
### Quick Start
For those that want to try `python-jamf` quickly here are some general steps:

 - Install Module & Requirements: `pip3 install jctl --user`
 - Create an Jamf Pro API User
 - Enter hostname, username, and password
 - Test: `conf-python-jamf -t`

For more details on the steps see below...


## Requirements

This is a Python 3 utility that depends on [python-jamf](https://github.com/univ-of-utah-marriott-library-apple/python-jamf). You can not use this utility without `python-jamf` installed first.

Please make sure you that you have meet these requirments by running the following commands.

```bash
python3
```

```python
import jamf
```
<a name="Installation"></a>

## Installation

Change the directory you would like it located in.

In the past, Apple has always pre-installed Python 2 with macOS. And still did come with the release of macOS 10.15 Catalina, but with the announcement of macOS Catalina, Apple also announced that in a “future version of macOS” there will be no pre-installed version of python. Currently, macOS does not include python3 and has never had it pre-installed by Apple.

You can get python3 with [Anaconda](https://www.anaconda.com/) or [Homebrew](https://brew.sh/).

```bash
brew install python3
```

```bash
python3
```

Change the directory you would like it located in.

#### Install Globally Using pip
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

#### Install for Current User using pip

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

#### Or Cloning Repository

```bash
git clone https://github.com/univ-of-utah-marriott-library-apple/jctl.git
```

For example...

```bash
$ git clone https://github.com/univ-of-utah-marriott-library-apple/jctl.git
Cloning into 'jctl'...
remote: Enumerating objects: 605, done.
remote: Counting objects: 100% (182/182), done.
remote: Compressing objects: 100% (94/94), done.
remote: Total 605 (delta 83), reused 163 (delta 71), pack-reused 423
Receiving objects: 100% (605/605), 241.45 KiB | 1.42 MiB/s, done.
Resolving deltas: 100% (290/290), done.
```


<a name="Patch"></a>

## Patch

Originally, it was a "patch" project that was focused on patch management including installer package management, patch management, including assigning package to patch definition, updating versions, version release branching (i.e. development, testing, production), and scripting and automation.

`patch.py` is a script designed to automate the patching process.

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

For example...

```bash
$ patch.py list
1Password 7
ATLAS.ti
Adobe AIR
Adobe Acrobat DC
Adobe Acrobat Reader DC
Adobe After Effects 2020
Adobe After Effects 2021 - Intel
Adobe Animate 2020
Adobe Animate 2021 - Intel
Adobe Audition 2020
Adobe Audition 2021 - Intel
Adobe Bridge 2020
Adobe Bridge 2021 - Intel
Adobe Character Animator 2020
Adobe Character Animator 2021 - Intel
Adobe Digital Editions
Adobe Dimension - Intel
Adobe Dreamweaver 2020
Adobe Dreamweaver 2021 - Intel
Adobe Flash Player
Adobe Illustrator 2020
Adobe Illustrator 2021 - Intel
Adobe InCopy 2020
Adobe InCopy 2021 - Intel
Adobe InDesign 2020
Adobe InDesign 2021 - Intel
Adobe Lightroom CC
Adobe Lightroom Classic
Adobe Media Encoder 2020
Adobe Media Encoder 2021
Adobe Photoshop 2020
Adobe Photoshop 2021
Adobe Prelude 2020
Adobe Prelude 2021
Adobe Premiere Pro 2020
Adobe Premiere Pro 2021
Adobe Premiere Rush
Adobe Shockwave Player
Adobe XD
Alfred
Amadeus Pro
Amphetamine
.
.
.
Xcode
YakYak
Zoom Plugin for Microsoft Outlook
Zotero
calibre
iMazing Profile Editor
iMovie
iTerm
macOS
texmaker
zoom.us
```



### List all Uploaded Packages

```bash
patch.py list --pkgs
```

For example...

```bash
$ patch.py list --pkgs
1password_7_7.4.1_2019.11.18_rcg.pkg
1password_7_7.4.3_2020.04.07_rcg.pkg
1password_7_7.4.4_2020.04.09_rcg.pkg
1password_7_7.5_2020.05.08_rcg.pkg
1password_7_7.6_2020.07.13_rcg.pkg
1password_7_7.7_2020.11.17_rcg.pkg
1password_7_7.8.1_2021.04.16_rcg.pkg
1password_7_7.8.2_2021.05.10_rcg.pkg
1password_7_7.8.3_2021.05.21_rcg.pkg
1password_7_7.8.4_2021.05.27_rcg.pkg
1password_7_7.8.5_2021.06.02_rcg.pkg
1password_7_7.8.6_2021.06.16_rcg.pkg
1password_7_7.8.7_2021.08.13_rcg.pkg
1password_7_7.8.8_2021.10.04_rcg.pkg
1password_7_7.8_2021.03.10_rcg.pkg
1password_7_7.9_2021.10.15_rcg.pkg
Anaconda3-2021.05-MacOSX-x86_64.pkg
.
.
.
zotero_5.0.74_2019.09.05_rcg.pkg
zotero_5.0.87_2020.05.18_rcg.pkg
zotero_5.0.96_2021.09.20_rcg.pkg
```


### List All Versions (and associated packages)

```bash
patch.py list --versions <Patch Name>
patch.py list --patches <Patch Name>
```
For example...

```bash
$ patch.py list --version Zotero
 5.0.96.3: zotero_5.0.96_2021.09.20_rcg.pkg
 5.0.96.2: -
 5.0.96.1: -
 5.0.96:  -
 5.0.95.3: -
 5.0.95.2: -
 5.0.95:  -
 5.0.94:  -
 5.0.93:  -
 5.0.92:  -
 5.0.91:  -
 5.0.90:  -
 5.0.89:  -
 5.0.88:  -
 5.0.87:  zotero_5.0.87_2020.05.18_rcg.pkg
 5.0.86:  -
 5.0.85:  -
 5.0.84:  -
 5.0.83:  -
 5.0.82:  -
 5.0.81:  -
 5.0.80:  -
 5.0.79:  -
 5.0.78:  -
 5.0.77:  -
 5.0.76:  -
 5.0.75:  -
 5.0.74:  zotero_5.0.74_2019.09.05_rcg.pkg
 5.0.73:  -
 5.0.72:  -
 5.0.71:  -
 5.0.70:  -
 5.0.69:  -
 5.0.68:  -
 5.0.67.3: -
 5.0.67:  -
 5.0.66:  -
 5.0.65:  -
 5.0.64:  -
 5.0.63:  -
 5.0.62:  -
 5.0.61:  -
 5.0.60:  -
 5.0.59:  -
 5.0.58:  -
 5.0.57:  -
 5.0.56:  -
 5.0.55.1: -
 5.0.55:  -
 5.0.54:  -
 5.0.53:  -
 5.0.52:  -
 5.0.51:  -
 5.0.50:  -
 5.0.49:  -
 5.0.48:  -
 5.0.47:  -
 5.0.46:  -
 5.0.45:  -
 5.0.44:  -
 5.0.43:  -
 5.0.42:  -
 5.0.41:  -
 5.0.40:  -
 5.0.39:  -
 5.0.38:  -
 5.0.37:  -
 5.0.36:  -
 5.0.35.1: -
 5.0.35:  -
 5.0.34.6: -
 5.0.34.5: -
 5.0.34.4: -
 5.0.34.3: -
 5.0.34.2: -
 5.0.34.1: -
 5.0.34:  -
 5.0.33:  -
 5.0.32:  -
 5.0.31:  -
 5.0.30:  -
 5.0.29:  -
 5.0.28:  -
 5.0.27:  -
 5.0.26:  -
 5.0.25:  -
 5.0.24:  -
 5.0.23:  -
 5.0.22:  -
 5.0.21:  -
 5.0.20:  -
 5.0.19:  -
 5.0.18:  -
 5.0.17:  -
 5.0.16:  -
 5.0.15:  -
 5.0.14:  -
 5.0.13:  -
 5.0.12:  -
 5.0.11:  -
 5.0.10:  -
 5.0.9:   -
 5.0.8:   -
 5.0.7:   -
 5.0.6:   -
 5.0.5:   -
 5.0.4:   -
 5.0.3:   -
 5.0.2:   -
 5.0.1:   -
 5.0:    -
```

And example...

```bash
$ patch.py list --pkg Zotero
zotero_5.0.74_2019.09.05_rcg.pkg
zotero_5.0.87_2020.05.18_rcg.pkg
zotero_5.0.96_2021.09.20_rcg.pkg
```

### List Patch Versions & Patch Policy

```bash
patch.py patch list --patch <Patch Name>
```

For example...

```bash
$ patch.py patch list --patch Zotero
5.0.87:  Guinea Pig - Lab -  Zotero
5.0.87:  Guinea Pig - Staff -  Zotero
5.0.87:  Stable - Lab -  Zotero
5.0.87:  Stable - Staff -  Zotero
5.0.87:  Tech - Main Boxes -  Zotero
5.0.87:  Tech - Test Boxes -  Zotero
```

### Update Patch Versions by Patch Policy

```bash
patch.py update <Name of Patch Policy> <Patch Version> <Patch Name>
```

#### Update Patch Version for Individual Patch Policy

For example...

```bash
$ patch.py update --tech 5.0.96.3 Zotero
```

```bash
$ patch.py update --guinea-pig 5.0.96.3 Zotero
```

```bash
$ patch.py update --stable 5.0.96.3 Zotero
```

#### Assign Package to New Patch Defintion Version

```bash
$ patch.py patch.py update --pkg <Patch Version> <Installer Package Name> <Patch Name>
```

For example...

```bash
$ patch.py update --pkg 5.0.96.3 zotero_5.0.96_2021.09.20_rcg.pkg Zotero
2021-10-15 15:40:45,526:     INFO: __main__ - update_softwaretitle_packages(): updating patch software title: Zotero (370)
2021-10-15 15:40:46,311:     INFO: __main__ - update_softwaretitle_packages(): succesfully updated: Zotero
```


### Modify Patch settings

The following requires the user to have Jamf Admin Privileges

```
patch.py info /PATH/TO/PACKAGE
patch.py upload /PATH/TO/PACKAGE
patch.py remove <PACKAGE NAME>
```
<a name="OtherScripts"></a>

## Other Scripts

The following scripts are preliminary scripts to update polcies en masse. Because they are still 0.1, we aren't making docs yet. But here they are if you want to check them out.

* `policy_categories.py`, allows you to change all policy categories at once
* `policy_packages.py`, allows you to change all policy packages at once

Please see the headers of these scripts for instructions. They aren't exactly normal scripts. This is still 0.1.
