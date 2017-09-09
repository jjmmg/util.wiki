* Remove all deleted files from repository:
`git ls-files --deleted -z | xargs -0 git rm `

* Subdirectory checkout with [git sparse-checkout](https://git-scm.com/docs/git-read-tree#_sparse_checkout)
  * New repository  
    `mkdir <repo> && cd <repo>`  
    `git init`  
    `git remote add –f --no-checkout <name> <url>`  
    `git config core.sparsecheckout true`  
    `echo some/dir/ >> .git/info/sparse-checkout`  
    `echo another/sub/tree >> .git/info/sparse-checkout`  
    `git pull <remote> <branch>`
  * Existing repository  
    `git config core.sparsecheckout true`  
    `echo some/dir/ >> .git/info/sparse-checkout`  
    `echo another/sub/tree >> .git/info/sparse-checkout`  
    `git read-tree -mu <head>`  