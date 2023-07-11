Here, we aim to compile a list of frequently asked questions (FAQs) regarding `jctl`. This section will provide answers and information to address some of the common queries you may have about this tool.

## Is it possible to get a Patch Management Report?

To obtain a comprehensive list of installed applications and their respective versions on your Macs, you can utilize the following command:

`jctl computers -S apps`

Executing this command will generate a CSV file containing information about the computers, installed applications, and their corresponding versions. Please note that this command may take some time to execute due to the processing involved.

If you wish to narrow down the search by specifying certain computers, you can utilize the following command:

`jctl computers -r regex -S apps`

Here is an abbreviated example of the output you can expect:

```
application,version,spare-01,spare-02,spare-04
"/Applications/Utilities/Adobe Sync/CoreSyncExtension/ACCFinderBundleLoader.app","5.14.2.1",X,,
"/Applications/Utilities/Adobe Sync/CoreSyncExtension/ACCFinderBundleLoader.app","5.14.3.1",,,
```

## How do I find which version of `jctl` I am using?

To check the installed version of jctl, use the following command:

`jctl --version`

For example, the output will resemble the following:

```
jctl --version
jctl 1.1.15
python_jamf 0.7.3 (0.6.9 required)
```

This command will display the version of jctl and any additional relevant information, such as the required version of the `python_jamf` library.