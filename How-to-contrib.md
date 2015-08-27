Now you have seen Harvey and you read all related to *[Code of Conduct](https://github.com/Harvey-OS/harvey/wiki/Code-of-Conduct)*, *[Getting Started](https://github.com/Harvey-OS/harvey/wiki/Getting-Started)*, *[Style Guide](https://github.com/Harvey-OS/harvey/wiki/Style-Guide)* and *[Debugging Harvey in gdb](https://github.com/Harvey-OS/harvey/wiki/Debugging-Harvey-in-gdb)*, it's time to tell how to contrib with Gerrit in our repo in *[gerrithub.io](https://review.gerrithub.io/#/admin/projects/Harvey-OS/harvey)*.

###Working with Gerrit

Some times you have committed a CL and now you're working in another one. Despiting fact that you must have been read *[Gerrit documentation](https://review.gerrithub.io/Documentation/index.html)*, now we share you a trick to not make pending one CL of another in your local repo. Avoiding by this method, common problems of merge conflicts.

We'll do a new local branch and lets call it, for example, _bootsie_ (supposing you're doing something with boot process):

    git checkout -b bootsie origin/master
    hack hack
    git commit -as
    git push
    hack hack
    git commit -as

you'll see two things pending.
If one of them gets through, then:

    git pull --rebase

If you need to change something about the first one, git rebase -i is your friend. You git rebase -i the 
ref before the first one, it drops you into an editor, you mark the one you want to change, 
it gets to that and stops, then:

    hack hack
    git add whatever
    git commit --amend
    git rebase --continue

Suppose you want to do some other feature.

    git checkout -b someotherfeature origin/master

and it's the same.