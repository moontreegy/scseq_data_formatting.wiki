## Commonly used commands for add scripts for a dataset
```bash
git pull # good habit to prepare start environment, sync with remote repository before start work

git checkout -b issue1 # create a new branch issue1 and enter in (1 is the reference issue number)

git branch -av # look current branch

git add README.md # add file to staging environment
git add . # add all the changed files to staging environment

git status # take a look at the status of the files

git commit -m "add 31644425_Mouse_Adipose" # commit things

git log # see commit just did

git push origin issue1 # upload local branch issue1 to remote repository

git checkout master # 转移到 master 分支，不然不能删除 issue 分支
```
## Other commonly used commands
```bash
git branch -d issue1 # remove local branch issue1, generally not hurry, can remove it several days later

git checkout issueYYY # 转到 issueYYY

git checkout -b issueZZZ origin/issueZZZ # 复制 issueZZZ

git mv old_name new_name # rename file

git rm file # remove file

gitx --all # visualize git tree, need install GitX app seperately

git clone git@github.com:moontreegy/scseq_data_formatting.git # get a local copy of an existing repository

# 注：commit 参数 -am 与 -m 不同的是 -m 提交需要先 git add <文件> 加入stage，然后才能commit提交，
# 而 -am 相当于 add 与 commit 的组合，可以直接 commit，但是前提是被改动的文件已被 tracked
```