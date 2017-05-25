
## Detached head

`git checkout <SHA>` 를 통해 HEAD를 이동 시키면 어떤 branch에 속해있는 commit인지 판단 할 수 없기 때문에 revision(branch)으로 부터 detach 된 상태로 변경된다. 

![](https://www.git-tower.com/learn/content/01-git/04-faq/13-detached-head-when-checkout-commit/01-checkout-branch-not-commit.png)

* references
  * [What's a "detached HEAD" in Git?](https://www.git-tower.com/learn/git/faq/detached-head-when-checkout-commit)

## checkout remote branch.

`git checkout -b branch origin/branch` 
`git checkout -t origin/branch`

* references 
  * [[Git]Clone으로 받은 저장소에 브랜치로 이동하기](http://minsone.github.io/git/how-do-i-clone-all-remote-branch)