## Development Server

We "highly" recommend that you set up a Jamf Pro development server testing `jctl` module or anything experimental or major changes on a development server before implementing it on your production server. In case something unexpected happens it only happens development server and **NOT** your production server.

For example, if you are a Jamf Cloud customer you can get a "sandbox" server that you can experiment and test things before moving to production. Or for on-premise instances, you get a "sandbox" license that you can set up in your server infrastructure.

### Docker

Using Docker Desktop on a Mac system, you can set up a Jamf Pro "sandbox" using `docker-compose`, and you can quickly set up and teardown without additional server infrastructure.

<p align="center">
<img src="https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/images/docker_mac_install.png" alt="Docker for Mac Jamf Pro Sandbox Server">
</p>

See the following GitHub repository [here](https://github.com/magnusviri/dockerfiles/tree/main/jamfpro) for instructions on this process.

Or here is an in-depth presentation, [Docker for Beginners](https://stream.lib.utah.edu/index.php?c=details&id=13418) by James Reynolds at the University of Utah, MacAdmins meeting.

## Virtual Environments

If you want to test & experiment with `jctl` before promoting it to be installed into your system site directories, a virtual environment provides one option.

### Installing in a virtual environment using `pipenv`

We are still learning, but to date, besides using a completely clean virtual machine or docker container, the best way we have found to deal with multiple pythons is to use [pipenv](https://github.com/pypa/pipenv).

- Install pipenv: `sudo pip3 install pipenv`
- Make a folder for your Pipfile: `mkdir jctl ; cd jctl`
- Install Module & Requirements: `pipenv install jctl`
- Activate the virtual environment: `pipenv shell`
- On your Jamf Pro server create a Jamf Pro API User
- Config: `conf-python-jamf`
- Enter hostname, username, and password
- Test: `conf-python-jamf -t`

### Installing in a virtual environment using `venv`

The venv module provides support for creating lightweight “virtual environments” with their own site directories, optionally isolated from system site directories. Each virtual environment has its own Python binary (which matches the version of the binary that was used to create this environment) and can have its own independent set of installed Python packages in its site directories.


#### Navigate to Virtual Environments Directory

If you store your virtual environments in a specific location, navigate to that directory:

 ```bash
cd /path/to/virtual_environments

```
If not, you might consider creating a directory to manage & store virtual environments:

 ```bash
mkdir /path/to/virtual_environments

```
Then change to the directory noted above.

#### Create `jctl` Virtual Environment

To create a virtual environment for `jctl` enter the following command:

```bash
% python3 -m venv jctl-env

```

This will create a virtual environment for you with the following files in the virtual environment directory `jctl-env`:

 - bin
 - include
 - lib
 - pyvenv.cfg

####  Activate `jctl` Virtual Environment

To activate the virtual environment, enter the following command:

```bash
% source jctl-env/bin/activate
(jctl-env)

```

To verify your virtual environment is activated, you can enter the following command:

```bash
% which python
/path/to/virtual_environments/jctl-env/bin/python

```

And you should get output that the python is within the `jctl-env` virtual environment directory.

And if you enter the following command you can get a list of packages installed in the virtual environment.

```bash
% pip list
Package     Version
----------- --------
pip         21.3.1
setuptools  28.8.0

```
#### Install `jctl`
Next, to install `jctl` in your virtual environment, enter the following command:

```bash
% pip3 install jctl

```

For example...

```bash
% pip3 install jctl
Collecting jctl
  Downloading jctl-1.1.15-py3-none-any.whl (16 kB)
Collecting python-jamf>=0.6.9
  Downloading python_jamf-0.7.3-py3-none-any.whl (118 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 118.7/118.7 KB 2.1 MB/s eta 0:00:00
Collecting keyring>=23.0.0
  Downloading keyring-23.5.0-py3-none-any.whl (33 kB)
Collecting requests>=2.24.0
  Downloading requests-2.27.1-py2.py3-none-any.whl (63 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 63.1/63.1 KB 2.2 MB/s eta 0:00:00
Collecting importlib-metadata>=3.6
  Downloading importlib_metadata-4.11.1-py3-none-any.whl (17 kB)
Collecting idna<4,>=2.5
  Downloading idna-3.3-py3-none-any.whl (61 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 61.2/61.2 KB 2.4 MB/s eta 0:00:00
Collecting charset-normalizer~=2.0.0
  Downloading charset_normalizer-2.0.12-py3-none-any.whl (39 kB)
Collecting certifi>=2017.4.17
  Downloading certifi-2021.10.8-py2.py3-none-any.whl (149 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 149.2/149.2 KB 5.1 MB/s eta 0:00:00
Collecting urllib3<1.27,>=1.21.1
  Downloading urllib3-1.26.8-py2.py3-none-any.whl (138 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 138.7/138.7 KB 5.4 MB/s eta 0:00:00
Collecting zipp>=0.5
  Downloading zipp-3.7.0-py3-none-any.whl (5.3 kB)
Installing collected packages: certifi, zipp, urllib3, idna, charset-normalizer, requests, importlib-metadata, keyring, python-jamf, jctl
Successfully installed certifi-2021.10.8 charset-normalizer-2.0.12 idna-3.3 importlib-metadata-4.11.1 jctl-1.1.15 keyring-23.5.0 python-jamf-0.7.3 requests-2.27.1 urllib3-1.26.8 zipp-3.7.0

```

To verify its installed properly, enter the following command:

```bash
% pip list
Package            Version
------------------ ---------
certifi            2021.10.8
charset-normalizer 2.0.12
idna               3.3
importlib-metadata 4.11.1
jctl               1.1.15
keyring            23.5.0
pip                22.0.3
python-jamf        0.7.3
requests           2.27.1
setuptools         49.2.1
urllib3            1.26.8
zipp               3.7.0

```


#### Configure Jamf Pro Credentials
Next, to configure your Jamf Pro server credentials, enter the following command:

```bash
% conf-python-jamf

Hostname (don't forget https:// and :8443): https://jamf.example.edu:8443
Username: [MyAPIUser]
Password: [hidden]
2021-11-19 21:11:15,100:     INFO: jamf.config.Config - save(): saving: /Users/[UserAccountName]/Library/Preferences/edu.utah.mlib.jamfutil.plist

```


#### Test the Connection
Next, to test the setup of `jctl` and your Jamf Pro server credentals & settings, enter the following command:

```bash
% conf-python-jamf -t
{'accounts': {'groups': None, 'users': {'user': {'id': '1', 'name': 'richard'}}}}

```

For more details on usage, please see [Testing Installation with Python](https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/Installing#testing-installation-with-python)

#### Exit Virtual Environment
After you are done testing the `jctl` virtual environment, you can exit with the following command:

```bash
% deactivate

```

If you want to start the `jctl` virtual environment in the future, change directory to the location you store your virtual environments and then enter the command:

```bash
% source jctl-env/bin/activate
(jctl-env)

```

## Troubleshooting

### Errors
Receiving errors using different aspects of `jctl`?

Here are some common errors and how to fix them:

#### Which `jctl` is Python using?

With Python having different locations where site-packages can be stored, it can be difficult to make sure that it is using the correct version. `jctl` is located in one of the site-package directories. To find the location we have to look at how Python uses site-packages. Python has a hierarchical list of directories it checks for the library.

The list can be found by using Python's site command.
 ```bash
python3 -m site

```
##### List Site-Package Directories
This produces the list of site-package directories Python checks.

 ```bash
% python3 -m site
sys.path = [
    '/Users/[UserAccountName]',
    '/opt/anaconda3/lib/python38.zip',
    '/opt/anaconda3/lib/python3.8',
    '/opt/anaconda3/lib/python3.8/lib-dynload',
    '/Users/[UserAccountName]/.local/lib/python3.8/site-packages',
    '/opt/anaconda3/lib/python3.8/site-packages',
    '/opt/anaconda3/lib/python3.8/site-packages/aeosa',
    '/opt/anaconda3/lib/python3.8/site-packages/locket-0.2.1-py3.8.egg',
]
USER_BASE: '/Users/[UserAccountName]/.local' (exists)
USER_SITE: '/Users/[UserAccountName]/.local/lib/python3.8/site-packages' (exists)
ENABLE_USER_SITE: True

```
The top directory in the list is the first place that Python tries to find the particular site-package. Perform a list on the directory and see if you find `jctl` there. Continue down the list until you have reached where pip has installed `jctl` for you.

To figure out where `pip` has installed `jctl` for you, use this command:
 ```bash
pip show jctl

```
In location it will display where PIP has installed `jctl`.
 ```bash
% pip show jctl
pip show jctl
Name: jctl
Version: 1.1.11
Summary: Command line tool that utilizes Python-Jamf
Home-page: https://github.com/univ-of-utah-marriott-library-apple/jctl
Author: The University of Utah
Author-email: mlib-its-mac@lists.utah.edu
License: MIT
Location: /Users/[UserAccountName]/.local/lib/python3.8/site-packages
Requires: python-jamf
Required-by:
```
By the time that you have reached the `pip` installed directory, the other `jctl` should have been discovered.

## Roadmap

Please see the [Roadmap in the jctl wiki](https://github.com/univ-of-utah-marriott-library-apple/jctl/wiki/Contribute#roadmap).

## Contributing

Please see the [Contribute page in the jctl wiki](https://github.com/univ-of-utah-marriott-library-apple/jctl/wiki/Contribute#how-to-contribute).
