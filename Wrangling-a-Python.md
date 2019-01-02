I am using Python for the first part of the whole DataBall extravaganza. That means I have to get a working environment. My main machine is a Mac mini - which is a unix machine. I don't have to mess with Windows which isn't well known for command line ease.

I have installed Python before this project. I had 2.7 and 3.7 already. I've found two ways of interacting with Python - through the command line by invoking python or via a GUI. My python 2.7 environment works by invoking python and the GUI works via IDLE. However I am having problems with getting the IDLE working for python3. I invoke the program and the window (all black!) hangs.

So I decided to re-install python3 and make sure that the correct hooks are linked:

`brew reinstall python3 --with-tcl-tk`

Everything was successful during the make and link. It was suggested that I update pip, setuptools and wheel

`pip3 install --upgrade pip setuptools wheel`

A little progress now. When I invoke idle3 I still get the black windows - but now mouse events and menu selections are allowed. Researching on the intertubes gives this lengthy explanation of an issue with Apple's TCL/Tkinter libraries. [IDLE on Mac](http://www.pythonnovice.com/2018/03/pythonorgs-fix-for-idle-on-mac.html)

Reading the above leads me to two paths. Try to fix the homebrew install or to install again from the Python open source official page (which says it fixes the tcl/tkinter). I'm trying Door No. 2. But first uninstall my present installation:

`brew uninstall python3`

Which seems to work fine. The installation of python3.72 seems to be okay as well. However I need to install root certificates according to the installer:

`pip install certifi`

Which gives:

`$ pip install certifi
-bash: /usr/local/bin/pip: /usr/local/opt/python/bin/python3.7: bad interpreter: No such file or directory`

pip is going to the old 3.7 installation. /usr/local/bin is the old location of pip as well. Looks like I have some path issues. (5 minutes later) Nope - not the path, I should use pip3 - newbie mistake! So:

`pip3 install certifi`

python3 command line comes up fine. Let's see if IDLE works. It points to the new install which is a good thing - and - the window comes up great!

Lesson learned: Sometimes trust the source installer.

