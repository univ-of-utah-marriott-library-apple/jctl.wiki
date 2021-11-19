## Installing

```bash
sudo pip3 install jctl
```

- On your Jamf Pro server create a Jamf Pro API User
- Configure: `conf-python-jamf`
- Enter hostname, username, and password
- Test: `conf-python-jamf -t`
- You should see something like `{'accounts': {'groups': None, 'users': {'user': {'id': '1', 'name': 'james'}}}}`

Everything that applies to `python-jamf` also applies to `jctl`. Please see the [`python-jamf` wiki](https://github.com/univ-of-utah-marriott-library-apple/python-jamf/wiki/Installing) for detailed installation and configuration instructions.

## Uninstall

```bash
sudo pip3 uninstall jctl
```