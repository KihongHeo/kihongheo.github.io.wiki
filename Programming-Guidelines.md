# Text Editing

- Do not use \tab; use whitespace because each editor interprets \tab differently.
- Use _n_ whitespaces for indentation (_n_ is different from languages).
- Remove trailing whitespace for better version control.
- Make one line within _n_ columns (_n_ is usually 80).
- Use readable variable names following the convention for each community (e.g., javaVariable, ocaml_variable).
- See the detailed instructions for each language in well-known style guides:
  * [Google Style Guide](http://google.github.io/styleguide)
  * [C++ Core Guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- Actively use many fancy editor plugins and utilities to handle above features automatically.
  * [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint)

# Version Control with Git

- If you work on a shared project repository, fork the main repository (say, _upstream_) into your GitHub account (say, _origin_) and clone _origin_ into your local machine (say, _local_).<br>
- Work on your forked repository, _origin_, mainly and then push it back to the main repository when you believe something is really done to share with your collaborators. A common workflow is as follows:
```
Fork upstream to origin in Github
Clone origin                                            : $ git clone <url_to_origin>
Add upstream as a remote repository                     : $ git remote add upstream <url_to_upstream>
While something to share is done:
|  While something big is done:
|  |  While something small is done:
|  |  |  Commit your work in the local repository       : $ git commit
|  |  EndWhile
|  |  Squash and reorganize the local commits by topic  : $ git rebase [options]
|  |  Push to origin                                    : $ git push origin
|  EndWhile
|  Carefully squash and reorganize the commits          : $ git rebase [options]
EndWhile
DON'T Squash and reorganize any public commits
Push to upstream                                        : $ git push upstream
```

- Actively commit to _local_ and refine your local commit history before pushing to _origin_ or _upstream_.<br>
  Clean up everything on your side and do not make unnecessary commits public such as fixing silly mistakes, compile errors, typos, and so on. To clean (i.e., change, squash, or reorder) the commit history, use `git rebase`, `git commit --amend` and so on. See [ProGit](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History).

- Create separate repositories for each independent program and put them together into a parent repository using `git submodule`.<br>
The developers can independently develop each module while the users can directly check out and play with a single project.

- Write `.gitignore` properly to hide all the irrelevant files when using `git status` and `git diff`.
- Double check using `git status` and `git diff` before you commit.
- Do not add binary files unless absolutely necessary.
- Do not `merge` branches; do `rebase` to make the commit history a single straight line.
- Do not change the history if it is published; all your collaborators will get into trouble.
- For the detailed information, see the [ProGit](https://git-scm.com/book) book.

# Research, System Building, and Experiment

- Implement in a top-down manner so that any members in your group can easily keep track of the status and contribute.<br>
  Build an end-to-end system as soon as possible and then keep expanding the coverage (e.g., functionality, performance, etc)

- Actively use the latest infrastructures (compiler, library, build system, etc) and explicitly specify the minimum requirements in the README file.

- Do not use comments unless they are real comments.<br>
If you want to disable some functionalities, remove it. If you want to optionally turn on the functionalities, make an option. If you do not know what to do, keep it in your local repository using `git stash` or a separate branch of your local repository until you find the answer.

- Make two separate repositories for the main artifact and experiments; do not include any project-specific benchmarks and configurations into the main repository.

- Warning is error; remove all the warnings before you push.