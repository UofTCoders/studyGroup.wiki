For those unfamiliar with GitHub or git, here's a step-by-step guide to contributing to the `studyGroup` repository for making a lesson.

# Step-by-step guide #

1. Fork the `studyGroup` into your GitHub account. See [this GitHub help for info on forking](https://help.github.com/articles/fork-a-repo/)
2. After it is forked, `git clone` from your terminal or Git Bash your new forked version of `studyGroup` onto your computer *from your account*. If you want it on your Desktop do:
  ```
  cd Desktop
  git clone https://github.com/YOUR-USERNAME/studyGroup.git 
  ```

  ...replacing YOUR-USERNAME with your own user name on GitHub (eg: mine would look like `git clone https://github.com/lwjohnst86/studyGroup.git`)
3. Type `ls` to confirm that the `studyGroup` folder was created. Then `cd studyGroup` and `git status` or `git log` to confirm that you are now in the new repo.
4. Add the original Study Group repo using this command:
  ```
  git remote add upstream https://github.com/UofTCoders/studyGroup.git
  git fetch upstream
  ```

5. Create a new folder in the `lessons` folder of `studyGroup` on your computer, naming it appropriately (without spaces) to the lesson you are planning on teaching.
6. Create a (preferably) [Markdown](https://help.github.com/articles/markdown-basics/) file (`.md`) or just a plain text file (`.txt`) of your lesson plan. The reason it should be Markdown or plain text is because GitHub renders the Markdown file into HTML so it's nicer to read on the site and for others. So please... use Markdown.
7. Save the new file in the git history:
  ```
  git add ./lessons/yourlesson/lessonfile
  git commit -m "Added file on lesson"
  ```

8. Push up to your GitHub repo:
  ```
  git push origin gh-pages
  ```
9. Submit a Pull Request *from* your GitHub account *into* the UofTCoders. Check [the GitHub help on Pull Requests](https://help.github.com/articles/using-pull-requests/)

**Note**: For those wanting to contribute regularly or who edit their repositories often, it's best to create a new branch for each PR you make.  For example, if you want to clean up some bits of the repo, you can follow a workflow such as this:

```
## Good to name the branch to reflect what you are doing.
git checkout -b cleaningUp 
## Make edits/changes/cleaning up
git add files-changed
git commit
git push origin cleaningUp
```

You can now make a pull request **of the `cleaningUp` branch**.  Once the pull request has been completed, you can delete the now old branch via:

```
git checkout gh-pages ## Move back to main branch
git branch --delete cleaningUp
## If you want to delete the remote branch too do:
git push origin --delete cleaningUp
## Update your main branch from the new upstream branch
git pull upstream gh-pages
```

# Questions and Answers #

We can develop this as we get questions.
