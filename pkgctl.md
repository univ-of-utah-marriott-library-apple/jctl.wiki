## Using pkgctl

More coming

## Jumpstarting a Jamf Pro Server

I'd like to show how you can jumpstart a brand new Jamf server using jctl and pkgctl. I have a brand new Jamf server running on my machine.

I've set the serial number, created the first user, accepted the Patch Management agreement, and configured jctl to point to my new server. I have done nothing else to the server.

First, let's create a patch software title for Zoom. Unfortunately, I need Zoom's code, 0F9, to do this. I got the code by creating the title with the web interface and then used jctl to print the record details (`patchsoftwaretitles -r Zoom -p name_id`). We plan on automating this eventually.

This creates a patch software title record for Zoom.

	jctl patchsoftwaretitles -c 0F9

Because I'm modifying the server, it will ask for confirmation first.

Let's create some package records for Zoom. I need to print the versions for Zoom and use those in my package names (for the naming convention).

	jctl patchsoftwaretitles -r Zoom -p
