## Git Config
git config is a powerful command in Git. You can use the Git configuration file to customize how Git works.git config is to invoke it with a configuration name, which will display the set value at that name.
for example
git config --global user.email "your_email@example.com".
The following configuration levels are available:

--local
By default, git config will write to a local level if no configuration option is passed. Local level configuration is applied to the context repository git config gets invoked in. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config.
--global
Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. ~ /.gitconfig on unix systems and C:\Users\\.gitconfig on windows
--system
System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos. The system level configuration file lives in a gitconfig file off the system root path.
For example--
git config --global user.email "your_email@example.com"

## Repository
A repository contains all of your project's files and each file's revision history. You can discuss and manage your project's work within the repository.
Repositories in GIT contain a collection of files of various different versions of a Project. These files are imported from the repository into the local server of the user for further updations and modifications in the content of the file. A VCS or the Version Control System is used to create these versions and store them in a specific place termed a repository. The process of copying the content from an existing Git Repository with the help of various Git Tools is termed cloning. Once the cloning process is done, the user gets the complete repository on his local machine. Git by default assumes the work to be done on the repository is as a user, once the cloning is done. Users can also create a new repository or delete an existing repository.
Repositories can be divided into two types based on the usage on a server. These are:

Bare Repositories: These repositories are used to share the changes that are done by different developers. A user is not allowed to modify this repository or create a new version for this repository based on the modifications done.
Non-bare Repositories: Non-bare repositories are user-friendly and hence allow the user to create new modifications of files and also create new versions for the repositories. The cloning process by default creates a non-bare repository if any parameter is not specified during the clone operation.

## Commit
It is used to record the changes in the repository. It is the next command after the git add Every commit contains the index data and the commit message. Every commit forms a parent-child relationship. When we add a file in Git, it will take place in the staging area. A commit command is used to fetch updates from the staging area to the repository.

The staging and committing are co-related to each other. Staging allows us to continue in making changes to the repository, and when we want to share these changes to the version control system, committing allows us to record these changes.

Commits are the snapshots of the project.
Since we have finished our work, we are ready move from stage to commit for our repo.
Adding commits keep track of our progress and changes as we work. Git considers each commit change point or "save point".

## Stages of a file - Untracked, Staged, Tracked & Modified/Dirty

A working tree in a Git Repository is the collection of files which are originated from a certain version of the repository. It helps in tracking the changes done by a specific user on one version of the repository. Whenever an operation is committed by the user, Git will look only for the files which are present in the working area, and not all the modified files. Only the files which are present in the working area are considered for commit operation. The user of the working tree gets to change the files by modifying existing files and removing or creating files. There are a few stages of a file in the working tree of a repository:

Untracked: In this stage, the Git repository is unable to track the file, which means that the file is never staged nor it is committed.
Tracked: When the Git repository tracks a file, which means the file is committed but is not staged in the working directory.
Staged: In this stage, the file is ready to be committed and is placed in the staging area waiting for the next commit.
Modified/Dirty: When the changes are made to the file i.e. the file is modified but the change is not yet staged.

## .gitignore
The .gitignore file tells Git which [files to ignore](https://github.com/github/gitignore) when committing your project to the GitHub repository. gitignore is located in the root directory of your repo.

The .gitignore file itself is a plain text document.
You may want to ignore certain files for multiple reasons:
The files contain sensitive data.
The files are system specific and do not need to exist on every machine’s copy.
Excluding the files maintains system [security](https://www.bmc.com/blogs/security-vulnerability-vs-threat-vs-risk-whats-difference/) rules and privileges. (Remember, Git repos only contain the files necessary to get tech support—not to share the entire software.)


## Diffing
Diffing is a function that takes two input data sets and outputs the changes between them. git diff is a multi-use Git command that when executed runs a diff function on Git data sources. These data sources can be commits, branches, files and more.
1. The usual use of git diff command that we can track the changes that have not been staged
2. The git diff command allows us to track the changes that are staged but not committed. We can track the changes in the staging area. To check the already staged changes, use the --staged option along with git diff command.

## Branching
In Git, a branch is a new/separate version of the main repository.Branches allow you to work on different parts of a project without impacting the main branch. When the work is complete, a branch can be merged with the main project.
You can even switch between branches and work on different projects without them interfering with each other.
Branching in Git is very lightweight and fast!
example :
git branch hello-world-images  (we created a new branch called "hello-world-images)
Git branches are effectively a pointer to a snapshot of your changes. When you want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes.

## Log command

