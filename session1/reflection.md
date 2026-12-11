# Session 1 Reflection

## Question 1: Commit History in Software Maintenance
A clear commit history helps mainteners understand how a project evolved over time and why specifics changes were made. Each Commit saves a snapshot with a message so developers do not have to guess what changed between versions. For example, if a team needed to check when project documentation or ignore rules were added in 'scm-lab-evidence', they could inspect the commits 'AAdd README for SCM evidence repository ','Add student name to README','Add gitignorr', and "Add session 1 notes'. Having small, descriptive commits makes it much easier to pinpoint where an issue started or to undo a problematic change safely.

## Question 2: Git vs GitHub
Git is the version control tool that runs locally on my computer to track snapshots, branches, and history in my working folder. GitHub is a cloud-based hosting service for Git repositories that adds collaboration features like pull request, issues, and automated checks. In my cousework, 'scm-lab-evidence' started as a local Git repository on my PC before I connected to GitHub to push, clone, and pull changes. Menawhile, 'skills-introduction-to-github' was hosted on Githubwhere I practiced branching, commiting, opening a pullrequest and merging in the browser.

##Question 3: Branching and Pull Request vs Direct Commits to main
Working on a branch and opening a pull request reduces the risk of breaking the main codebase or pushing half-finished work directly into 'main'. Changes stay isolated on a separate branch such as 'my-first-batch' in the Github Skills exercise untill they are ready to be reviewed and checked. A pull request gives teammate or automated checks a clear place to inspect the changes before merging them into 'main'. If something needs fixing, you can update or close the branch without leaving 'main; in a broken state. 

##Question 4: Commands like 'git init', 'git add', 'git commit', 'git status, 'git diff', git merge', 'git branch -d', and 'git restore' only changed my local repository and working folder on my computer. 'gitremote add origin' also only registered the remote URL locally in my Git configuration. The commands that interacted with or updated GitHub were 'git push', 'git clone' and 'git pull'.

## Part 1 Concept Table
Repository = A project folder together with its full recorded history of snapshots, branches and commits tracked by Git
Working tree (working directory) = the actual files and folders on my computer where i view, create , edit and save project files
Staging area (index) = the area where i select specific changes with 'gitadd' to include in the next commit
commit = a saved snapshot of tracked project changes in history, stored with a message, authordetails and timestamp
branch = a movable pointer to a commit line that lets me develop changes seperatly befre merging them. 
merge = combining changes from one branch into another branch to bring their work and history together
remote = a version of the repository hosted on another server or service, such as 'origin' on GitHub, used for sincing.
Push/pull/clone = clone copies a remote repository locally for the first time, push upload local commits to a remote, and pull downloads and merges remote commits into the current local branch.
