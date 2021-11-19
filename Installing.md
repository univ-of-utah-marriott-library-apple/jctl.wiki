## Installing

```bash
sudo pip3 install jctl
```

- On your Jamf Pro server create a Jamf Pro API User
- Configure: `conf-python-jamf`
- Enter hostname, username, and password
- Test: `conf-python-jamf -t`
- You should see something like `{'accounts': {'groups': None, 'users': {'user': {'id': '1', 'name': 'james'}}}}`

Everything that applies to `python-jamf` also applies to `jctl`. Please see the [python-jamf wiki](https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/Installing) for detailed installation and configuration instructions.

## Uninstalling

```bash
sudo pip3 uninstall jctl
```

It will look something like this.

```
sudo pip3 uninstall jctl
Found existing installation: jctl 1.1.13
Uninstalling jctl-1.1.13:
  Would remove:
    /usr/local/bin/jctl
    /usr/local/bin/patch.py
    /usr/local/bin/pkgctl
    /usr/local/lib/python3.10/site-packages/jctl-1.1.13.dist-info/*
Proceed (Y/n)? y
  Successfully uninstalled jctl-1.1.13
```