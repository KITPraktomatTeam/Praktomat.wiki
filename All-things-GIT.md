## Subtree merge

Merges other project into this one similar to submodules, but are easier to checkout.
See:

http://progit.org/book/ch6-7.html and 

http://help.github.com/subtree-merge/


`--squash` gets rid of the other project commit history

`-s subtree` did put stuff where it didn't belong - use `-s ours` instead

	$ git remote add -f LBForum git://github.com/juanpex/LBForum.git
	$ git commit -merge --squash -s ours --no-commit LBForum/master
	S quash commit -- not updating HEAD
	Automatic merge went well; stopped before committing as requested
	$ git merge --read-tree --prefix=src/praktomat/lbforum/ -u LBForum/master:lbforum
	$ git read-treread-tree --prefix=media/lbforum/ -u LBForum/master:lbforum/media
	$ git read-trecommit -m "Merge LBForum into src/praktomat/lbforum/ and media/lbforum/. See http://help.github.com/subtree-merge/"
	[master 63c9e9b] Merge LBForum into src/praktomat/lbforum/ and media/lbforum/. See http://help.github.com/subtree-merge/
