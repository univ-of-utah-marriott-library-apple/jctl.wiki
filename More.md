<a name="Uninstall"></a>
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
    /usr/local/bin/jamfconfig
    /usr/local/bin/jctl
    /usr/local/bin/patch.py
    /usr/local/bin/pkgctl
    /usr/local/bin/setconfig.py
    /usr/local/lib/python3.10/site-packages/jctl-1.1.11.dist-info/*
Proceed (Y/n)? Y
  Successfully uninstalled jctl-1.1.11
```
### Local Git Repository

If you cloned the `jctl` repository to your local system. Simply use Finder or terminal to remove the corresponding parent directory.

```bash
rm -rf /path/to/jctl_repo
```

<a name="Contributors"></a>
## Contributors

- Sam Forester
- James Reynolds
- Topher Nadauld
- Tony Williams
- O'Ryan Hampton
- Richard Glaser
