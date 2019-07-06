Welcome to the pymodules wiki!
![](https://previews.dropbox.com/p/thumb/AAex-oqZJqMMO71Sfs99fafbDgSK27OiQEHxzx7INgI4Cc6TgeixedmgGABOzoTOEHcTP_Miflp2qeUCJyyJPeNjgbXkrYhXpBuuQ6EZWW7lckEufJDeZVQUvkq9csTbciX5tyS9EgMfOgcNpQ4BXKFSYe7OxQXPtkRTZ4aocYivQg-RHnhMHwLsd9KWJPcvlDTS3ZXFdJ_r16bh_arV6I9YghsY8swJ7ADqYXDrsLteKaxsFwigVBLS4oS9e6nm-OMzBTdj02cWbBIxYDTalay1NvI_jnM3nx4u9mmvYTHEkrjgGw0j5KnaxKBPhRtxkBTndDFDSOyY2l1CGPZKmc2NXDcVROBAWqgeclcVyP_Du2HDFKnte3a5hkUOGlo1okNZ8w6Pkq_7DrOo3Hw6hiFy89UDGI-EyT3IdjhD2NAuUwXxoOd8bIVwxeBYrr_R9H1MOlpmKre_8rE2H03BaD70/p.png?fv_content=true&size_mode=5)
PastedGraphic-1.png

In a terminal run python

Then
>>> import sys
>>> print(sys.path)

Which gives you your current 	PYTHONPATH

we want to add to this, so cut & paste it to a file vscode somewhere you’ll need it later

We’ll have a python directory for all all python modules, and we’ll call it pymodule

I’ve setup a repository on your GitHub 

So you’ll need to clone this 

> git clone https://github.com/lucyatodd/pymodules.git

I’ve cloned it under /Development/python

This may be where you keep your project too.

PastedGraphic-2.png

You’ll now need to edit your .bash_profile 

> cd ~/

make a backup

> cp .bash_profile .bash_profile.save.1

> nano .bash_profile 

and add this, well not quite this

PastedGraphic-4.png

You’ll need the paths that came out of >>> print(sys.path)

And you need a path to our pymodules directory

Once you’ve edited you’re .bash_profile you can reactivate it to get the changes to take effect

> source ~/.bash_profile

To check that you now have PYTHONPATH variable

> env | grep PYTHON

and that’s it.![import-sys](https://www.dropbox.com/s/wta1fbdsmsr2iay/import-sys.png?dl=0)