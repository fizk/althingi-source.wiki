##Lets get started.

OK, there is this repo on GitHub and you want to work on it... no problem. You have probable done this million times, before but here we go.

First you clone the repo onto your local machine.

```sh
$ git clone http://the/path/to/repo
```

Git will go ahead and fetch all the files from the remote repo and create one on your local drive. Once that's done, you have a local working copy of the code that you can get to work on.... well not so fast.

### Branch
It's not a good idea to be working on the exact same codebase as others in your team. You could, with all your good intensions start work on something and then venture into something that is completely wrong. Want you have to do is to create a new _branch_. A version of the code that is synced to the original code but can wonder into its own direction, do its own thing and if you are happy with it, merge it back into the main branch. If not, it can be thrown away and never to be heard from again.

So lets start by giving this some names that we can use to refer to it later.

The main branch, the branch that holds the actual code is usually called **master**. Into master goes code that has been tested and scrutinised, debated and validated. **Master** should always be in a runnable state.

What we need here is our own development branch.

In your terminal, once located inside your root directory of your project, run

```sh
$ git branch
```
 It will give you a list of all branched that are on your local repo.

```sh
* master
```

If you just started work, the only branch that you have will see is master. See how it is prepended with a star? This is git telling you that you are currently on branch **master**.

So lets make a new one. This involves _checking out_ a branch that doesn't exists yet and giving it a name.

```sh
$ git checkout -b new-test-branch
```
See this little `-b` ? that means: _checkout this branch and create it if it doesn't exist_. If you now request a list of branches on your local drive you will be prompted with this.

```sh
$ git branch

  master
* new-test-branch
```

You are on your new branch and you can begin to develop. You most likely know the rest. You can add a file to the stage, you can commit it, you can push it to the remote repo.

```sh
$ git add . //adds all modified files to the stage
$ git commit -m "Make you comment count"
$ git push origin new-test-branch
```

This last command is a little bit tricky. See, you are not on **master**, you are on your **new-test-branch** and you need to push your changes onto that branch.

When you commit a branch that doesn't yet exist onto the remote repo, what is called a **Pull Request** is created on GitHub

![](https://help.github.com/assets/images/help/pull_requests/pull-request-review-page.png) 

See this faint yellow box that has a green button in it saying **Create pull request**. Push it, it will create the pull request for you.

Enter a description. As you develop this branch, this description has to be updated. This is important as it helps other developers to understand that this PR (pull request) is all about and what it is trying to accomplish.

If the PR has something to do with front-end design, submit some screenshot. If you are developing complicated flow or external system interactions; post a diagram. Be creative but remember that you are doing this for other to understand what you are doing. This description also helps new developers to the project as it will outline how that system was built and why some decisions were made.

### Code review
Now that you have a branch and a PR you would like to get other team members to have a look at it. Send a friend the URL to your PR and he/she can look at it. Your team mate can comment on a per-line bases.

A branch should go through many iterations of development -> review -> modification -> (back to development) before it is finally merged with master.

Issues, big or small should be reported here.

Here GitHub provides many handy tools. First, you can find your (or others) PR here
<img width="68" alt="screen shot 2015-08-08 at 1 09 46 pm" src="https://cloud.githubusercontent.com/assets/386336/9148830/1c4c0fd0-3dcf-11e5-8b8e-dafdfd780a4a.png">

Once you have found the PR you are looking for, you can review the description, look at conversations, look at all commits and look at the files that have changed.

<img width="573" alt="screen shot 2015-08-08 at 1 10 13 pm" src="https://cloud.githubusercontent.com/assets/386336/9148836/4ea6931a-3dcf-11e5-8592-bc69b2e0921a.png">

Inside the _Files Changed_ you can comment in individual files on a per-line bases by clicking the blue plush symbol.

<img width="499" alt="screen shot 2015-08-08 at 1 10 45 pm" src="https://cloud.githubusercontent.com/assets/386336/9148843/8c263cae-3dcf-11e5-956c-0c79741339e5.png">

Just hover over the line with your mouse to get the button

### Rebase
While you are working on your branch, the **master** could get updated but your branch does not. What you have to do is to get newest version of master into your branch. To do that you have to **rebase**.

First of, make sure you have everything committed in your branch.

Next go back to the **master** branch.
```sh
$ git checkout master
```
Now pull all changes down into **master**
```sh
$ git pull
```
Your **master** is in sync.

Now go back to your **new-test-branch**. You can do that in two ways
```sh
$ git checkout new-test-branch
```
Or, since that was the last branch you were on, you can just do
```sh
$ git checkout -
```
(Linux user will recognise this - (dash) command)

What we now want to to is get the new **master** into your branch. When do a `git rebase`. What git will do is to set that the state of your branch to the state when you first branched of. Then it will apply all commits from the master onto your branch. At this point, master and your branch are in the same state. Next it will apply all our commit on top of that.

Lets look at that again

![git-rebase](https://cloud.githubusercontent.com/assets/386336/9148698/2dfb331e-3dca-11e5-98ab-3452ef99c77a.png)

1. You have branched of **master** and added some commits. The **master's** HEAD is pointing to the beginning of your branch. (that is what the thin black arrow is referring to).
2. As you add more commits onto your branch, more commits are being piled onto **master**. The back arrow is getting out of sync.
3. Rebase begins. Your commits are put to the side. All new commits from **master** are being piled onto the beginning of your branch.
4. Now your commits are being stacked on top of your branch. Here is where all conflicts and bad things can happen. (don't worry, I'll explain how to resolve that later on).
5. Rebase is complete. Pay special notice how the thin black line has moved. Is really important to understand that your _break-of_ point from **master** has now been altered and the HEAD has changed.

And this is how we do this in git. 

```sh
$ git rebase master
```
Tells git that you want to sync with _your_ **master**, and so the process begins.

You could see something like this

```sh
First, rewinding head to replay your work on top of it...
Applying: Issue 135 homepage refresh
Using index info to reconstruct a base tree...
<stdin>:17: trailing whitespace.
      %h4 
warning: 1 line adds whitespace errors.
Falling back to patching base and 3-way merge...
Auto-merging app/views/layouts/application.html.haml
CONFLICT (content): Merge conflict in app/views/layouts/application.html.haml
Failed to merge in the changes.
Patch failed at 0001 Issue 135 homepage refresh

When you have resolved this problem run "git rebase --continue".
If you would prefer to skip this patch, instead run "git rebase --skip".
To check out the original branch and stop rebasing run "git rebase --abort".
````

This line tells you that there was a conflict `CONFLICT (content): Merge conflict in app/views/layouts/application.html.haml`. What you have to do is to go into that file and manually resolve this issue. Once done, go back to the terminal and `add` it. But do NOT commit that change.

```sh
$ git add app/views/layouts/application.html.haml
```

Then you have to continue with the rebase process.

```sh
git rebase --continue
```

This can happen many times over the course of the `rebase` process as git will ask you to resolve conflicts with every commit you have made on your branch.

And now you are good to go... so you add some changes and now you want to push them to the remote repo. But when you do

```sh
$ git push origin new-test-branch
```

git says it can't... what?!? how come. Remember how I said in list item 5 that the HEAD pointer has changed (the thin black line has moved up). Indeed it has, you have changed history and you need to force it into the remote repo. use `-f` for this.

```sh
$ git push -f origin new-test-branch
```

### Merge.
Now you are at the end of the line with this PR. You have done everything that you said you would do and all your tests are passing. You want your code to go into master. To easy, head over to GitHub and merge. At the bottom of your PR is a button to do just that.

![](https://zapier.cachefly.net/storage/photos/aced3cd6b468b73e553978c1808339f5.png)

But it is grey and it won't allow me to merge. No worries, go through the **rebase** process again and this will resolve it self.

![](https://guides.github.com/activities/hello-world/merge-button.png)

Now you can press the green button and your branch will be merged into master.

At this point your branch is kinda dead. You will not work on it anymore. So you go back to **master**. You update it. You create a new branch and the whole process begins again.


### More commands.
Git has a lot of commands and most of the time use only a few of them.

Here are some that I use.

#### Status
```sh
$ git status
```

Will show you what has been checked in and what not.

### Diff
```sh
$ git diff /some/file/name
```
Shows you the difference between current file and the state it was in at last `commit`.

### Log
```sh
$ git log
```

Shows you the timeline of current branch.