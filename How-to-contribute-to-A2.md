This wiki describes how to contribute to A2

## 1. Create your own fork.

Should be done only once. Skip this step if you already forked the main repo.

  1.1 login to Github

  1.2 Go to https://github.com/igroglaz/srvmgr

  1.3 Click Fork 

[[https://github.com/serg-bloim/a2env/blob/wiki/fork.png]]

After these steps you end up with an identical repository residing under your name. This is a copy of the main repo and it is safe to do any risky staff in your own repo. It won't mess up with the main repo.

## 2. Prepare your local repo

Should be done only once. Skip this step if you already forked the main repo.

  2.1 Copy your repo git url
![](https://github.com/serg-bloim/a2env/blob/wiki/2019-11-12%2014_44_22-serg-bloim_srvmgr.png)
  2.2 Clone repo somewhere on your system
```
cd <path>
git clone <paste your URL here>
```
  2.3 Setup upstream(main) repository. The upstream repo is required to get updates done by other developers.
```
git remote add upstream https://github.com/igroglaz/srvmgr.git
```
## 3. Get latest updates from the main repo.

This step is important before any new work you wanna do. It will minimize any conflicts in the future.

  3.1 Fetch from all repositories. This will now affect any local files. It will just download git history files to your computer.
```
git fetch --all
```
  3.2 Clean up local changes. 
Before moving forward you need to remove any local changes(files that you changed, but not committed). There are plenty of ways how to achieve this. I will show two of them: reset and stash.

Reset. Use this approach if you will not need your uncommitted changes in the future. it will simply discard any uncommitted changes. To do reset, use the following command in Git bash:
```
git reset --hard
```
Stash. Stash is a storage for uncommitted changes in git. You can put your changes to stash and take them later. Read in google about git stash.
```
git stash
```

  3.3 Create a new branch for your work.

It is a good advice to start any new feature in a new branch.
```
git checkout --detach upstream/master  
git checkout -b feature/my-new-feature # 
git push -u origin
```
These commands do the following: 
- moves the current(HEAD) pointer to latest change of upstream master.
- creates a new branch.
- creates a remote branch in your personal repo.

## 4. Change files
## 5. Make a commit

Use `git status` to see the state of your local repo. It will show all modified files.
Before the actual commit you need to mark all files to be committed with `git add`
You can see an example of my commit commands:
```
a2fan@a2box MINGW64 /c/a2land/src/server/srvmgr (feature/my-new-feature)
$ git status
On branch feature/my-new-feature
Your branch is up to date with 'sbel/feature/my-new-feature'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    ipch/srvmgr-fe27fe07/srvmgr-3542a227.ipch
        modified:   postbuild/server.mp
        modified:   srvmgr.sdf

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        new_file.cpp
        srvmgr.opensdf

no changes added to commit (use "git add" and/or "git commit -a")

a2fan@a2box MINGW64 /c/a2land/src/server/srvmgr (feature/my-new-feature)
$ git add postbuild/server.mp *.cpp
warning: CRLF will be replaced by LF in new_file.cpp.
The file will have its original line endings in your working directory

a2fan@a2box MINGW64 /c/a2land/src/server/srvmgr (feature/my-new-feature)
$ git status
On branch feature/my-new-feature
Your branch is up to date with 'sbel/feature/my-new-feature'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   new_file.cpp
        modified:   postbuild/server.mp

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    ipch/srvmgr-fe27fe07/srvmgr-3542a227.ipch
        modified:   srvmgr.sdf

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        srvmgr.opensdf


a2fan@a2box MINGW64 /c/a2land/src/server/srvmgr (feature/my-new-feature)
$ git commit -m 'My very important change. All the details for the change....'
[feature/my-new-feature f8773f8] My very important change. All the details for the change....
 2 files changed, 3 insertions(+)
 create mode 100644 new_file.cpp

a2fan@a2box MINGW64 /c/a2land/src/server/srvmgr (feature/my-new-feature)
$ git push
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 447 bytes | 149.00 KiB/s, done.
Total 5 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To https://github.com/serg-bloim/srvmgr.git
   0ae7de7..f8773f8  feature/my-new-feature -> feature/my-new-feature

a2fan@a2box MINGW64 /c/a2land/src/server/srvmgr (feature/my-new-feature)

```
## 6. Make a Pull Request
6.1 Go to your repo on GitHub and create a PR
![](https://github.com/serg-bloim/a2env/blob/wiki/2019-11-12%2014_39_26-serg-bloim_srvmgr.png)
![](https://github.com/serg-bloim/a2env/blob/wiki/2019-11-12%2014_40_11-Comparing%20igroglaz_master...serg-bloim_feature_my-new-feature%20%C2%B7%20igroglaz_srvmgr.png)