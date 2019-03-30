# A Common Scenario
```sh
# on master branch
$ git checkout new_feature

# now on new_feature branch
# do something & commit
# meanwhile, someone else pushed commits to origin

$ git fetch origin/master      # fetch someone else’s commits
$ git rebase origin/master 

# now new_feature’s history becomes:
# master head -> someone else’s commits -> your new commits

$ git checkout master
# on master branch

$ git rebase new_features
# now, your master and new_features have the same history:
# old master head -> someone else’s commits -> your new commits (new master head)

$ git push
# now, your master and origin/master have the same history:

$ git branch -D new_feature
# done
```