## Introduction

`jctl` is a generic CRUD (create, read, update, delete) utility for Jamf Pro records. `jctl` also includes some functionality aimed for specific record types using `-S` but for now it's main usage is for CRUD operations. No matter which operation you're performing, the basic syntax is as follows.

	jctl <plural_record_type> (-cud) (options)

Without any options, `jctl` defaults to reading data. You can do one of the other options by specifying `-c`, `-u`, or `-d`. You must specify a record type to work with, and it must be in the plural form. To get the latest list of supported records use `jctl -h` (see below for the output at the time of this writing).

`jctl` is not limited by the following examples. Because `jctl` is generic, these are only some of the things it can do, basically things that we've done ourselves and written down so we don't have to figure it out again.

## Getting Help

To display help use the help command with `jctl` you can enter the following arguments:

`jctl --help` or `jctl -h`

For example..

```bash
ctl -h
usage: jctl [-h] [-c [CREATE ...]] [-u UPDATE] [-d]
            [-S SUB_COMMAND [SUB_COMMAND ...]] [-n [NAME ...]] [-i [ID ...]]
            [-r [REGEX ...]] [-s SEARCHPATH] [-l] [-p PATH] [-j]
            [--quiet-as-a-mouse] [-C CONFIG] [-v] [--use-the-force-luke]
            [--andele-andele]
            [record]

positional arguments:
  record                Valid Jamf Records are: advancedcomputersearches,
                        advancedmobiledevicesearches, advancedusersearches,
                        buildings, byoprofiles, categories, classes,
                        computerconfigurations, computerextensionattributes,
                        computergroups, computerreports, computers,
                        departments, directorybindings,
                        diskencryptionconfigurations, distributionpoints,
                        dockitems, ebooks, ibeacons,
                        jsonwebtokenconfigurations, ldapservers,
                        macapplications, managedpreferenceprofiles,
                        mobiledeviceapplications, mobiledevicecommands,
                        mobiledeviceconfigurationprofiles,
                        mobiledeviceenrollmentprofiles,
                        mobiledeviceextensionattributes,
                        mobiledeviceinvitations,
                        mobiledeviceprovisioningprofiles, mobiledevices,
                        netbootservers, networksegments,
                        osxconfigurationprofiles, packages,
                        patchexternalsources, patchinternalsources,
                        patchpolicies, patchsoftwaretitles, peripherals,
                        peripheraltypes, policies, printers,
                        removablemacaddresses, scripts, sites,
                        softwareupdateservers, userextensionattributes,
                        usergroups, users, vppaccounts, vppassignments,
                        vppinvitations, webhooks

optional arguments:
  -h, --help            show this help message and exit
  -c [CREATE ...], --create [CREATE ...]
                        Create jamf record (e.g. '-n <rec_name> [other]')
  -u UPDATE, --update UPDATE
                        Update jamf record (e.g. '-u general={} -u name=123')
  -d, --delete          Delete jamf record
  -S SUB_COMMAND [SUB_COMMAND ...], --sub-command SUB_COMMAND [SUB_COMMAND ...]
                        Execute subcommand for record
  -n [NAME ...], --name [NAME ...]
                        Search for exact name match
  -i [ID ...], --id [ID ...]
                        Search for id matches
  -r [REGEX ...], --regex [REGEX ...]
                        Search for regular expression matches
  -s SEARCHPATH, --searchpath SEARCHPATH
                        Search for a path (e.g. '-s general/id==152'
  -l, --long            List long format
  -p PATH, --path PATH  Print out path (e.g. '-p general -p serial_number')
  -j, --json            Print json (for pretty pipe to `prettier --parser
                        json`)
  --quiet-as-a-mouse    Don't print anything
  -C CONFIG, --config CONFIG
                        path to config file
  -v, --version         print version and exit
  --use-the-force-luke  Don't ask to delete. DANGER! This can delete
                        everything!
  --andele-andele       Don't pause 3 seconds when updating or deleting
                        without confirmation. DANGER! This can delete
                        everything FAST!
```

The help command is a Command Prompt command that's used to provide more information on on the `jtcl` command. You can use the help command at any time to learn more about a command's usage and syntax, like which options are available and how to actually structure the command to use its various options.

## The jctl Workflow

All of the following examples were created by running `jctl <record_type>`, finding a record, printing the long form of the record `jctl <record_type> -n <name> -l`, and then finding the specific data that we wanted to work with. This is kind of the intended workflow.

Why? Because we didn't want to write API's to change all of this data. We wanted it to be completely generic so that you aren't limited by an API that depends on us writing and maintaining. Yes, this exposes all of the guts of Jamf Pro to you, but we think we've done it in a way that can be digested (as opposed to doing this with `curl` or something else).

## Read

Reading is the default action so you do not need to specify any flags to read.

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

## Create

To create a record you have to specify a name. Some record types require more data, and we haven't solved that problem yet.

Create a blank policy.

	 jctl policies -c "install zoom"

## Update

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


## Delete

Warning, moments after this feature was added a Jamf Pro server had to be restored from backup (in excitement someone forgot to add the `-C dev_server.plist` option). If you don't filter, `-d` will delete all records of the specified type. Since the feature was added a confirmation was also added. It can be bypassed with the intentionally long flag `--use-the-force-luke` and an additional warning can be bypassed by adding `--quiet-as-a-mouse` and a delay can be bypassed by adding `--andele-andele`. These flags are really only for scripts and so they're intentionally long and have no shortcuts. I hope you script doesn't have any bugs. You have been warned.

This will delete all computers after asking for confirmation.

	jctl computers -d

Delete all computers that have not contacted the server since 2020.

	jctl computers -d -s general/last_contact_time~=2020

## Subcommands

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