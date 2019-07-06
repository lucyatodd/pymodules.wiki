# Setting Up Modules

In a terminal run python

Then

`>>> import sys`

`>>> print(sys.path)`

Which gives you your current 	
PYTHONPATH

we want to add to this, so cut & paste it to a file vscode somewhere you’ll need it later

We’ll have a python directory for all all python modules, and we’ll call it pymodule

I’ve setup a repository on your GitHub 

So you’ll need to clone this 

`> git clone https://github.com/lucyatodd/pymodules.git`

I’ve cloned it under 

`/Development/python`

This may be where you keep your project too.

PastedGraphic-2.png

You’ll now need to edit your .bash_profile 

`> cd ~/`

make a backup

`> cp .bash_profile .bash_profile.save.1`

`> nano .bash_profile `

and add this, well not quite this

PastedGraphic-4.png

You’ll need the paths that came out of

`>>> print(sys.path)`

And you need a path to our pymodules directory

Once you’ve edited you’re .bash_profile you can reactivate it to get the changes to take effect

`> source ~/.bash_profile`

To check that you now have PYTHONPATH variable

`> env | grep PYTHON`

and that’s it.!
