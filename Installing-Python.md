## Installing Python on macOS

Skip this if you have Python and know how to find it.

It is October 2022, the latest macOS is 12.6. There are so many ways to install Python on macOS. And it is all very confusing. Here's an attempt to explain it a little.

Starting with macOS 12.3 Monterey, [macOS no longer includes Python](https://www.jamf.com/blog/python2-is-gone-apple-macos/). However, macOS does come with` /usr/bin/python3`, which is a stub that asks if you want to install the command line developer tools. Executing `/usr/bin/python3` and proceeding with the prompt is one way to get Python. Basically `/usr/bin/python3` will be replaced with a real version of python.

You can also install Python using the [official installer](https://www.python.org/downloads/macos/). If you do it this way, it will be located at:

`/Library/Frameworks/Python.framework/Versions/3.10/bin/python3`

You can also install Python by installing [Anaconda](https://www.anaconda.com/products/distribution) (or one of its derivate projects). If you do it this way, it will be located either at /opt/anaconda or in the user home directory at `~/opt/anaconda`.

If you have already installed [Homebrew](https://brew.sh/), you can install it with that (`brew install python`). In this case it will be located in `/opt/homebrew/bin/python3` on an Apple Silicon Mac, or `/usr/local/bin/python3` if it's Intel.

### `python` vs `python3`

Are you confused yet? If not, then let's talk about the difference between the `python` and `python3` binaries. Up until macOS 12.3, the default `python` referred to `/usr/bin/python`, which was Python 2. Apple removed this in 12.3. So starting in macOS 12.3, there's a `python3` but not a `python`. Apple's Command Line tools, the official Python, and Brew only install `python3`. But Anaconda installs both `python3` and `python`. So if you have Anaconda installed, you'll also have a `python` and `pip`. But unlike the earlier macOS 12.2 and earlier, these python's point to `python3`.

### PATH

If you're still not confused, let's talk about the PATH environment variable. When I first learned Unix and heard the 2 words, "environment variable", I wondered what the climate and outside weather had to do with the computer. It took me a while to figure out it simply meant a variable in the Terminal window that only lasted as long as the Terminal window.

The PATH environment variable tells the shell to know where to look for binaries. By default the PATH is set to "`/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin`" (this is set in `/etc/paths`). So if you type `python3` in the Terminal, it will look in each of these locations, in order, for an executable named `python3`. The first one it finds is the one it will use.

- `/usr/local/bin`
- `/usr/bin`
- `/bin`
- `/usr/sbin`
- `/sbin`

You can find out which `python3` is going to be executed by typing `which python3`. You can view the PATH variable by typing `echo $PATH`.

If you install the official Python, there is an installer option, "Shell profile updater", which will add "`/Library/Frameworks/Python.framework/Versions/3.10/bin/`" to the PATH by modifying the file `~/.zprofile`.

If you install Homebrew it will instruct you to modify your path yourself (by modifying `~/.zprofile`).

If you install Anaconda, there is an installer option to also fix the path, in this case by modifying `~/.zshrc`. Because `~/.zshrc` runs after` ~/.zprofile`, Anaconda will modify the PATH last, meaning its python will take precedence (tricky them) over all other pythons that are installed. If you want to change this, you need to modify the PATH variable yourself.

Note, __none__ of these installers modify the path the way it should be modified, by putting a file inside of /etc/paths.d. Why is that the only correct way to modify the path? Because if it's in /etc/paths.d, all users and all shells will get the paths correct. Because they don't do this, all of these installers only fix the path for the user that is logged in and only for the default shell. Sad.

`jctl` calls `/usr/bin/env python3`.

`/usr/bin/env` basically checks the PATH variable for `python3` and runs that. So your PATH being correct is crucial for `jctl` to work.

Note, a Python virtual environment solves the PATH problem for you. However, you still need to know which python you are using when you create a virtual environment.

### Where is `python-jamf` installed?

Each version of Python has a library folder associated with it. Apple's Command Line Tools python has a library folder (`/Library/Python/3.9/site-packages`). The official Python has its library folder (`/Library/Frameworks/Python.framework/Versions/3.10/lib/python3.10/site-packages`). Anaconda has a library folder (`/opt/ancaonda3/lib/python3.9/site-packages` or `~/opt/ancaonda3/lib/python3.9/site-packages`). The same with Brew's Python. It is a mess.

You can't find which `python-jamf` you are using by executing `pip3 show python-jamf`.
