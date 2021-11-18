## jctl

`jctl` is a generic CRUD (create, read, update, delete) utility for Jamf Pro records. `jctl` also includes some functionality aimed for specific record types using `-S` but for now it's main usage is for CRUD operations. No matter which operation you're performing, the basic syntax is as follows.

	jctl <plural_record_type> (-cud) (options)

Without any options, `jctl` defaults to reading data. You can do one of the other options by specifying `-c`, `-u`, or `-d`. You must specify a record type to work with, and it must be in the plural form. To get the latest list of supported records use `jctl -h`.

`jctl` is not limited by the following examples. Because `jctl` is generic, these are only some of the things it can do, basically things that we've done ourselves and written down so we don't have to figure it out again.

All of the following examples were created by running `jctl <record_type>`, finding a record, printing the long form of the record `jctl <record_type> -n <name> -l`, and then finding the specific data that we wanted to work with. This is kind of the intended workflow.

Why? Because we didn't want to write API's to change all of this data. We wanted it to be completely generic so that you aren't limited by our API. Yes, this exposes all of the guts of Jamf Pro to you, but we think we've done it in a way that is digestable (as opposed to using `curl` or something else).

<a name="<a name="jctlGettingHelp"></a>
### Getting Help

To display help use the help command with `jctl` you can enter the following arguments:

`jctl --help` or `jctl -h`

For example..

```bash
 jctl --help
usage: jctl [-h] [-C CONFIG] [-v] [-n [NAME [NAME ...]]] [-r [REGEX [REGEX ...]]] [-i [ID [ID ...]]] [-s SEARCHPATH] [-l] [-j] [--quiet-as-a-mouse] [-p PATH] [-d] [-c [CREATE [CREATE ...]]] [-u UPDATE] [--use-the-force-luke] [--andele-andele] [-S SUB_COMMAND [SUB_COMMAND ...]]
            [record]

positional arguments:
  record                Valid Jamf Records are: advancedcomputersearches, advancedmobiledevicesearches, advancedusersearches, buildings, byoprofiles, categories, classes, computerconfigurations, computerextensionattributes, computergroups, computerreports, computers, departments,
                        directorybindings, diskencryptionconfigurations, distributionpoints, dockitems, ebooks, ibeacons, jsonwebtokenconfigurations, ldapservers, macapplications, managedpreferenceprofiles, mobiledeviceapplications, mobiledevicecommands,
                        mobiledeviceconfigurationprofiles, mobiledeviceenrollmentprofiles, mobiledeviceextensionattributes, mobiledeviceinvitations, mobiledeviceprovisioningprofiles, mobiledevices, netbootservers, networksegments, osxconfigurationprofiles, packages,
                        patchexternalsources, patchinternalsources, patchpolicies, patchsoftwaretitles, peripherals, peripheraltypes, policies, printers, removablemacaddresses, scripts, sites, softwareupdateservers, userextensionattributes, usergroups, users, vppaccounts,
                        vppassignments, vppinvitations, webhooks

optional arguments:
  -h, --help            show this help message and exit
  -C CONFIG, --config CONFIG
                        path to config file
  -v, --version         print version and exit
  -n [NAME [NAME ...]], --name [NAME [NAME ...]]
                        Search for exact name match
  -r [REGEX [REGEX ...]], --regex [REGEX [REGEX ...]]
                        Search for regular expression matches
  -i [ID [ID ...]], --id [ID [ID ...]]
                        Search for id matches
  -s SEARCHPATH, --searchpath SEARCHPATH
                        Search for a path (e.g. '-p general,id==152'
  -l, --long            List long format
  -j, --json            Print json (for pretty pipe to `prettier --parser json`)
  --quiet-as-a-mouse    Don't print anything
  -p PATH, --path PATH  Print out path (e.g. '-p general -p serial_number')
  -d, --delete          Delete jamf record
  -c [CREATE [CREATE ...]], --create [CREATE [CREATE ...]]
                        Create jamf record (e.g. '-n <rec_name> [other]')
  -u UPDATE, --update UPDATE
                        Update jamf record (e.g. '-u general={} -u name=123')
  --use-the-force-luke  Don't ask to delete. DANGER! This can delete everything!
  --andele-andele       Don't pause 3 seconds when updating or deleting without confirmation. DANGER! This can delete everything FAST!
  -S SUB_COMMAND [SUB_COMMAND ...], --sub-command SUB_COMMAND [SUB_COMMAND ...]
                        Execute subcommand for record
```

The help command is a Command Prompt command that's used to provide more information on on the `jtcl` command. You can use the help command at any time to learn more about a command's usage and syntax, like which options are available and how to actually structure the command to use its various options.

<a name="<a name="jctlRead"></a>
### Read (default)

To print the names of all records of a specific type just specify the record type. The following command will print the names of all computer records.

	jctl computers

To print the name of just one record, you search by name (`-n`) or id (`-i`).

	jctl computers -n mac_pro

	jctl computers -i 14

To filter records by regular expression use `-r`.

	jctl computers -r "^mac\d"

To print all of the data add `-l` (for long).

	jctl computers -r "^mac\d" -l

To search for a specific value in a record use `-s`.

	jctl policies -s self_service/self_service_icon==None

Search operators include ==, !=, and ~= (for regular expression search).

To print specific values use `-p`.

	jctl policies -p self_service/self_service_icon

Print the policy name, category, and other trigger (as json).

	jctl policies -p general/name -p general/category/name -p general/trigger_other -j

Find all policies that are run at startup

	jctl policies -s general/trigger_startup==true

View all of the policy self service descriptions.

	jctl policies -p general/name -p self_service/self_service_description -j

<a name="<a name="jctlCreate"></a>
### Create

To create a record you have to specify a name. Some record types require more data, and we haven't solved that problem yet.

Create a blank policy.

	 jctl policies -c "install zoom"

<a name="<a name="jctlUpdate"></a>
### Update

Updating can be tricky. We haven't tested every scenario, but we have run into problems when a list of items doesn't exist. For example, if a policy doesn't have any packages configured, you can't just add a package. Here's a workflow.

This sets the package filename (category needs to be set to blank for "No category assigned" or else it errors).

	jctl packages -n zoom.pkg -u filename=zoom.pkg -u category=''

Create a blank policy.

	jctl policies -c "install zoom"

This adds the package to a policy that doesn't have packages set up yet.

	jctl policies -r "install zoom" -u package_configuration/packages="{'package': {'name': 'zoom.pkg', 'action': 'Install'}}"

You can remove packages from all policies that match the regular expression "install zoom".

	jctl policies -r "install zoom" -u package_configuration/packages="{}"

If a package is already set, it can be changed like the following.

	jctl policies -r "install zoom" -u package_configuration/packages/package/name=zoom.pkg

Update a policy computer group.

	jctl policies -p general/name -p scope -s scope/computer_groups==None -s scope/departments==None -s scope/all_computers==false -s scope/computers==None -u scope/computer_groups="{'computer_group': {'id': '872', 'name': 'Students'}}"

Change a policy self service description.

	jctl policies -n "Install Brave" -u self_service/self_service_description="Brave 901.15.99"

<a name="<a name="jctlDelete"></a>
### Delete

Warning, moments after this feature was added a Jamf Pro server had to be restored from backup (in excitement someone forgot to add the `-C dev_server.plist` option). If you don't filter, `-d` will delete all records of the specified type. Since the feature was added a confirmation was also added. It can be bypassed with the intentionally long flag `--use-the-force-luke` and an additional delay and warning can be bypassed by adding `--quiet-as-a-mouse`. You have been warned.

	jctl computers -d

Delete all computers that have not contacted the server since 2020.

	jctl computers -d -s general/last_contact_time~=2020

### Subcommands

Subcommands are specific to certain record types.

Print a script (named msupdate.sh).

	 jctl scripts -n msupdate.sh -p script_contents

Print a script that looks good (named msupdate.sh).

	 jctl scripts -n msupdate.sh -S script_contents

Show the policies, patch policies, and computer groups that a package is referenced by. NOTE: because this command download a lot data from the server, it takes a long time before anything is shown.

	jctl packages -S usage

Print a csv file with computers on one axis, and all apps and their versions on the other axis.

	jctl computers -S apps

Show the patch policies for each patch software title.  It lists patch software titles, followed by policies.

	 jctl patchsoftwaretitles -S patchpolicies

View PatchSoftwareTitles packages.

	 jctl patchsoftwaretitles -S packages

Set the package for a version.

	 jctl patchsoftwaretitles -S set_package_for_version

Match PatchSoftwareTitles definition versions with packages named that fit the regex
".*<name>-<version>.pkg".

	 jctl patchsoftwaretitles -S set_all_packages

Set a version for PatchPoliciy.

	 jctl patchpolicies -r Zoom -S set_version 5.6

Print policy data for a spreadsheet application.

	jctl policies -S spreadsheet

<a name="<a name="jctlJumpstartJamfProServer"></a>
### Jumpstarting a Jamf Pro Server

First, let's create a patch software title for Zoom. Unfortunately, I need Zoom's code, 0F9, to do this. I got the code by creating the title with the web interface and then used jctl to print the record details. We plan on automating this eventually.

This creates a patch software title record for Zoom.

	jctl patchsoftwaretitles -c 0F9

Because I'm modifying the server, it will ask for confirmation first.

Let's create some package records for Zoom. I need to print the versions for Zoom and use those in my package names (for the naming convention).

	jctl patchsoftwaretitles -r Zoom -p

## pkgctl

More coming

<a name="Patch"></a>
## Patch

Originally, this project was "patch" and it focused on patch management, including installer package management, patch management, assigning package to patch definition, updating versions, version release branching (i.e. development, testing, production), and scripting and automation.

Note, that some of the functionality of "patch" is specific to the Marriott Library's environment & usage and will not work properly for other environments. We will need to make functionality generic to work in all environments.

Some of the functionality has been moved to `jctl`. We are trying to migrate the rest of the functionality and hope to eventually remove the `patch.py` tool.

For now, it is still included.

`patch.py` is a script designed to automate the patching process.

<a name="PatchGettingHelp"></a>
## Getting Help

```bash
patch.py --help
patch.py list --help
patch.py upload --help
patch.py remove --help
patch.py info --help
patch.py update --help
```

<a name="PatchListTitleNames"></a>
## List all Patch Management Title Names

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

<a name="PatchListUploadedPackages"></a>
## List all Uploaded Packages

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

<a name="PatchListVersionsAndPackages"></a>
## List All Versions (and associated packages)

```bash
patch.py list --versions <Patch Name>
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
 5.0.9:	-
 5.0.8:	-
 5.0.7:	-
 5.0.6:	-
 5.0.5:	-
 5.0.4:	-
 5.0.3:	-
 5.0.2:	-
 5.0.1:	-
 5.0:	 -
```

And example...

```bash
$ patch.py list --pkg Zotero
zotero_5.0.74_2019.09.05_rcg.pkg
zotero_5.0.87_2020.05.18_rcg.pkg
zotero_5.0.96_2021.09.20_rcg.pkg
```

<a name="PatchListVersionsAndPatchPolicy"></a>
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

<a name="PatchUpdateVersionsByPatchPolicy"></a>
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

<a name="PatchAssignPackageToPatchDef"></a>
#### Assign Package to New Patch Definition Version

```bash
$ patch.py update --pkg <Patch Version> <Installer Package Name> <Patch Name>
```

For example...

```bash
$ patch.py update --pkg 5.0.96.3 zotero_5.0.96_2021.09.20_rcg.pkg Zotero
2021-10-15 15:40:45,526:	  INFO: __main__ - update_softwaretitle_packages(): updating patch software title: Zotero (370)
2021-10-15 15:40:46,311:	  INFO: __main__ - update_softwaretitle_packages(): succesfully updated: Zotero
```

### Modify Patch settings

The following requires the user to have Jamf Admin Privileges

```
patch.py info /PATH/TO/PACKAGE
patch.py upload /PATH/TO/PACKAGE
patch.py remove <PACKAGE NAME>
```
