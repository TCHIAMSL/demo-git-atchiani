origin	https://github.com/TCHIAMSL/demo-git-atchiani.git (fetch)
origin	https://github.com/TCHIAMSL/demo-git-atchiani.git (push)
origin	https://github.com/TCHIAMSL/demo-git-atchiani.git (fetch)
origin	https://github.com/TCHIAMSL/demo-git-atchiani.git (push)
* main 980243d [origin/main] Ajout du README
* main 980243d [origin/main] Ajout du README
16/12/2026 11:33:11,22 
Already up to date.
origin	https://github.com/TCHIAMSL/demo-git-atchiani.git (fetch)
origin	https://github.com/TCHIAMSL/demo-git-atchiani.git (push)
ssh-origin	git@github.com:TCHIAMSL/demo-git-atchiani.git (fetch)
ssh-origin	git@github.com:TCHIAMSL/demo-git-atchiani.git (push)
* main 0add621 [origin/main] Journal du socle
16/12/2026 11:40:42,86 
Etape 7 16/12/2026 11:45:21,75 
From https://github.com/TCHIAMSL/demo-git-atchiani
   0add621..32aecbc  main       -> origin/main
Updating 0add621..32aecbc
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
Etape 8 
* 32aecbc Add line about online modification
* 0add621 Journal du socle
* 58752e3 Ajout du README
* 980243d Ajout du README
To https://github.com/TCHIAMSL/demo-git-atchiani.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/TCHIAMSL/demo-git-atchiani.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
16/12/2026 12:04:35,63 
To https://github.com/TCHIAMSL/demo-git-atchiani.git
 + 7574312...8819ff1 main -> main (forced update)
warning: in the working copy of 'journal.md', LF will be replaced by CRLF the next time Git touches it
error: unable to unlink old 'journal.md': Invalid argument
fatal: could not reset --hard
Created autostash: f0a336c
Everything up-to-date
To https://github.com/TCHIAMSL/demo-git-atchiani.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/TCHIAMSL/demo-git-atchiani.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
Etape 13, essai 2 17/12/2026 13:56:07,57 
To https://github.com/TCHIAMSL/demo-git-atchiani.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/TCHIAMSL/demo-git-atchiani.git'
fatal: It seems that there is already a rebase-merge directory, and
I wonder if you are in the middle of another rebase.  If that is the
case, please try
	git rebase (--continue | --abort | --skip)
If that is not the case, please
	rm -fr ".git/rebase-merge"
and run me again.  I am stopping in case you still have something
valuable there.

To https://github.com/TCHIAMSL/demo-git-atchiani.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/TCHIAMSL/demo-git-atchiani.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
Etape 15 : rebase rejoue apres coup sur une branche temporaire 
warning: skipped previously applied commit 72346ac
hint: use --reapply-cherry-picks to include skipped commits
hint: Disable this message with "git config set advice.skippedCherryPicks false"
Rebasing (1/1)
Successfully rebased and updated refs/heads/rejeu.
Reponse du push : 787f764..26119ab main -> main 
https://github.com/TCHIAMSL/demo-git-atchiani/commit/62cabce
https://github.com/TCHIAMSL/demo-git-atchiani/issues/1