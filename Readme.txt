--Create Folder, Files, and Branches

Administrator@DESKTOP-MSJPL5R MINGW64 ~ (master)
$ mkdir VILLAPUS_IT120_Act1

Administrator@DESKTOP-MSJPL5R MINGW64 ~ (master)
$ cd VILLAPUS_IT120_Act1

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ touch Profile.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ touch Education.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ touch Background.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ touch Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ touch Test.py

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git init
Initialized empty Git repository in C:/Users/Administrator/VILLAPUS_IT120_Act1/.git/

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git add .

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   Background.txt
        new file:   Education.txt
        new file:   Profile.txt
        new file:   Readme.txt
        new file:   Test.py


Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git commit -m "Initial commit - Added all base files"
[master (root-commit) 652ea67] Initial commit - Added all base files
 5 files changed, 14 insertions(+)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 Test.py

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git status
On branch master
nothing to commit, working tree clean

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git add .

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git commit -m "Add initial info to files"
On branch master
nothing to commit, working tree clean

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git branch VILLAPUS_B1

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git branch VILLAPUS_B2

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git branch VILLAPUS_B3

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git branch VILLAPUS_B4

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git status
On branch master
nothing to commit, working tree clean


--CHECKOUT BRANCH 1

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git checkout VILLAPUS_B1
Switched to branch 'VILLAPUS_B1'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git merge master
Already up to date.

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git add Profile.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git commit -m "Added additional details in Profile.txt"
[VILLAPUS_B1 1f9c05a] Added additional details in Profile.txt
 1 file changed, 7 insertions(+), 1 deletion(-)

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git status
On branch VILLAPUS_B1
nothing to commit, working tree clean

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ ^C

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git branch
* VILLAPUS_B1
  VILLAPUS_B2
  VILLAPUS_B3
  VILLAPUS_B4
  master

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git add Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git commit -m "Add commands to Readme.txt"
[VILLAPUS_B1 d0aa730] Add commands to Readme.txt
 1 file changed, 117 insertions(+)


--CHECKOUT BRANCH 2

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B1)
$ git checkout VILLAPUS_B2
Switched to branch 'VILLAPUS_B2'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git status
On branch VILLAPUS_B2
nothing to commit, working tree clean

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git add Education.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git commit -m "Added College details in Education.txt"
[VILLAPUS_B2 5688fdf] Added College details in Education.txt
 1 file changed, 4 insertions(+), 1 deletion(-)

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git checkout VILLAPUS_B1 -- Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git status
On branch VILLAPUS_B2
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git add Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git commit -m "Insert commands to Readme.txt"
[VILLAPUS_B2 b69afca] Insert commands to Readme.txt
 1 file changed, 155 insertions(+)


--CHECKOUT BRANCH 3

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B2)
$ git checkout VILLAPUS_B3
Switched to branch 'VILLAPUS_B3'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git status
On branch VILLAPUS_B3
nothing to commit, working tree clean

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git add Background.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git commit -m "Add info into Background.txt and remove Test.py"
[VILLAPUS_B3 11adca6] Add info into Background.txt and remove Test.py
 1 file changed, 3 insertions(+), 1 deletion(-)

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git rm Test.py
rm 'Test.py'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git status
On branch VILLAPUS_B3
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        deleted:    Test.py


Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git commit -m "Remove Test.py"
[VILLAPUS_B3 06f7415] Remove Test.py
 1 file changed, 2 deletions(-)
 delete mode 100644 Test.py

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git checkout VILLAPUS_B2 -- Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git status
On branch VILLAPUS_B3
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git add Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git commit -m "Insert commands to Readme.txt"
[VILLAPUS_B3 25b3ba2] Insert commands to Readme.txt
 1 file changed, 211 insertions(+)


--CHECKOUT BRANCH 4

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B3)
$ git checkout VILLAPUS_B4
Switched to branch 'VILLAPUS_B4'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git checkout VILLAPUS_B3 -- Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git rm Test.py
rm 'Test.py'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git commit -m "Removed Test.py"
[VILLAPUS_B4 da8d073] Removed Test.py
 2 files changed, 211 insertions(+), 2 deletions(-)
 delete mode 100644 Test.py

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git status
On branch VILLAPUS_B4
nothing to commit, working tree clean

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git add Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git commit -m "Insert Commands"
[VILLAPUS_B4 3f7f34d] Insert Commands
 1 file changed, 33 insertions(+)

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git checkout master
Switched to branch 'master'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git checkout VILLAPUS_B1 -- Profile.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git checkout VILLAPUS_B2 -- Education.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git checkout VILLAPUS_B3 -- Background.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git checkout VILLAPUS_B4 -- Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Background.txt
        modified:   Education.txt
        modified:   Profile.txt
        modified:   Readme.txt


Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git commit -m "All information combined"
[master 2627017] All information combined
 4 files changed, 258 insertions(+), 3 deletions(-)

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git status
On branch master
nothing to commit, working tree clean


--Link local repo to GitHub and push.
--Push all branches to my GitHub Account.

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git remote add origin https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1.git

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (master)
$ git branch -M main

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (main)
$ git push -u origin main
info: please complete authentication in your browser...
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 8 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (13/13), 2.38 KiB | 487.00 KiB/s, done.
Total 13 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (main)
$ git push origin VILLAPUS_B1
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 1.46 KiB | 375.00 KiB/s, done.
Total 6 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), done.
remote:
remote: Create a pull request for 'VILLAPUS_B1' on GitHub by visiting:
remote:      https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1/pull/new/VILLAPUS_B1
remote:
To https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1.git
 * [new branch]      VILLAPUS_B1 -> VILLAPUS_B1

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (main)
$ git push origin VILLAPUS_B2
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 1.50 KiB | 767.00 KiB/s, done.
Total 6 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local object.
remote:
remote: Create a pull request for 'VILLAPUS_B2' on GitHub by visiting:
remote:      https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1/pull/new/VILLAPUS_B2
remote:
To https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1.git
 * [new branch]      VILLAPUS_B2 -> VILLAPUS_B2

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (main)
$ git push origin VILLAPUS_B3
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 8 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (8/8), 1.74 KiB | 356.00 KiB/s, done.
Total 8 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 1 local object.
remote:
remote: Create a pull request for 'VILLAPUS_B3' on GitHub by visiting:
remote:      https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1/pull/new/VILLAPUS_B3
remote:
To https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1.git
 * [new branch]      VILLAPUS_B3 -> VILLAPUS_B3

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (main)
$ git push origin VILLAPUS_B4
Enumerating objects: 8, done.
Counting objects: 100% (8/8), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 1.53 KiB | 522.00 KiB/s, done.
Total 6 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 1 local object.
remote:
remote: Create a pull request for 'VILLAPUS_B4' on GitHub by visiting:
remote:      https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1/pull/new/VILLAPUS_B4
remote:
To https://github.com/evabalingitvillapus/VILLAPUS_IT120_Act1.git
 * [new branch]      VILLAPUS_B4 -> VILLAPUS_B4

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (main)
$ git checkout VILLAPUS_B4
Switched to branch 'VILLAPUS_B4'

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git add Readme.txt

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git commit -m "Added all git commands to Readme.txt in B4 branch"

Administrator@DESKTOP-MSJPL5R MINGW64 ~/VILLAPUS_IT120_Act1 (VILLAPUS_B4)
$ git push origin VILLAPUS_B4
