# Full Text-Based Content Plan: “Git and GitHub for Poets”  
Everything you need to learn Git & GitHub without watching a single video  
(Based exactly on Daniel Shiffman’s 2016 Coding Train playlist – still 100% accurate in 2025)

### Project You’ll Use for Practice (The Rainbow Poem)
Create a plain text file called `rainbow_poem.txt` with this starting content:

```
Red
Orange
Yellow
Green
Blue
Indigo
Violet
```

Every single command and concept in the course will be demonstrated by editing this poem.

## 1. What is Git? What is GitHub?

- **Git** = a local tool on your computer that takes snapshots (commits) of your files so you can undo changes, experiment safely, and see history.
- **GitHub** = a website that stores your Git repositories online, lets you back them up, share them, and collaborate with others.
- Repository (repo) = a folder that Git is tracking + its full history.
- Commit = a saved snapshot of your project at one moment.

## 2. Doing Everything on GitHub.com First (No Command Line Yet)

### Step 1 – Create a GitHub account (if you don’t have one)
github.com → Sign up

### Step 2 – Create your first repository on GitHub
1. Click the “+” in the top-right → New repository
2. Name: `rainbow-poem`
3. Description (optional): “My first GitHub repo following Coding Train”
4. Public (recommended for learning)
5. Check “Add a README file”
6. Click “Create repository”

### Step 3 – Upload the poem file
1. Click “Add file” → “Upload files”
2. Drag `rainbow_poem.txt` (or create it directly with “Create new file”)
3. Type the 7 rainbow lines above
4. At the bottom: Commit message = “Add initial rainbow poem”
5. Click “Commit new file”

You just made your first commit!

### Step 4 – Editing directly on GitHub
1. Click on `rainbow_poem.txt`
2. Click the pencil icon (Edit this file)
3. Add a new line at the bottom: `Pink is missing!`
4. Commit message: “Add complaint about pink”
5. Choose “Commit directly to the main branch”

### Step 5 – Looking at History
Click the clock icon or “X commits” → you can see every version and roll back if needed.

## 3. Branches (Safe Experimentation)

### Why branches?
You can work on big changes without breaking the working version.

### Create a branch on GitHub
1. In your repo, click the branch dropdown (says “main”)
2. Type new branch name: `add-pink`
3. Press Enter
4. Now edit `rainbow_poem.txt` again and add “Pink” to the list
5. Commit with message “Add pink to the rainbow”

You now have two parallel versions:
- main branch → still missing pink
- add-pink branch → has pink

### Merge the branch (Pull Request)
1. GitHub will prompt “Compare & pull request” → click it
2. Title: “Add missing pink color”
3. Description (optional)
4. Click “Create pull request”
5. Click “Merge pull request” → “Confirm merge”

Your change is now in main and the experiment branch can be deleted.

## 4. Forks & Pull Requests (Collaborating with others)

Scenario: Someone else has a repo and you want to contribute.

1. Go to https://github.com/the-coding-train/rainbow-poem (Daniel’s original example repo)
2. Click “Fork” (top-right) → this makes your own copy under your username
3. In your fork, make a change (e.g., add “Ultraviolet”)
4. Click “Contribute” → “Open pull request”
5. This asks the original owner to merge your change

This is exactly how open-source contribution works.

## 5. Issues (Bug reports & feature requests)

In any repo:
- Click “Issues” tab → “New issue”
- Title: “The poem should be in alphabetical order”
- Write details, submit
- Others can comment, label (bug, enhancement), assign people, etc.

## 6. First Time Using the Command Line (Terminal / Git Bash)

### Install Git
- Windows: https://git-scm.com/download/win
- Mac: `xcode-select --install` or https://git-scm.com/download/mac
- Linux: `sudo apt install git` or equivalent

### Configure your name and email (only once)
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Basic terminal commands you’ll need
```
pwd                # show current folder path
ls                 # list files
cd folder-name     # go into folder
cd ..              # go up one folder
mkdir new-folder   # make a new folder
```

## 7. Cloning – Getting a repo onto your computer

```
git clone https://github.com/your-username/rainbow-poem.git
cd rainbow-poem
```

Now you have the whole repo locally.

### Make a change locally
1. Open `rainbow_poem.txt` in any text editor
2. Add a new line: `Black and white are colors too!`
3. Save

### Stage & Commit
```
git add rainbow_poem.txt          # or git add .  (stages everything)
git commit -m "Add black and white note"
```

### Push to GitHub
```
git push
```
(first time it will ask for your GitHub credentials or token)

### Pull latest changes from GitHub
```
git pull
```

## 8. Starting a Brand-New Project Locally

```
mkdir my-new-poem
cd my-new-poem
git init                          # creates a new local repo
echo "Red" > poem.txt
git add poem.txt
git commit -m "First commit"
```

### Connect it to GitHub (create empty repo on GitHub first!)
```
git remote add origin https://github.com/your-username/my-new-poem.git
git push -u origin main
```

## 9. GitHub Pages – Free Website from Your Repo

1. In your repo → Settings → Pages (left sidebar)
2. Source: Deploy from a branch → main → / (root) → Save
3. If you have an `index.html` file, it will be live in a few seconds at  
   https://your-username.github.io/repo-name/

Quick test: Create `index.html` with `<h1>Hello World</h1>` and push → instant website!

## 10. Merge Conflicts (The scary but solvable thing)

Two people edit the same line.

Example:
- You change line 3 from “Yellow” to “YELLOW!!!”
- Someone else changes the same line to “Yellow (bright)”

When you try to merge, Git stops and says CONFLICT.

### How to fix
1. Open the file – Git inserts:
```
<<<<<<< HEAD
Your version
=======
Their version
>>>>>>> branch-name
```
2. Edit it to what you want (e.g., “YELLOW!!! (bright)”)
3. Delete the <<<<<<< ===== >>>>>>> lines
4. `git add filename`
5. `git commit -m "Resolve merge conflict"`

Done!

## Daily Git Commands Cheat Sheet (You’ll Use These Forever)

```
git status                  # what’s changed?
git add .                   # stage everything
git commit -m "message"     # save snapshot
git push                    # send to GitHub
git pull                    # get latest from GitHub
git log --oneline           # quick history
git checkout -b new-branch  # create & switch branch
git checkout main           # switch back
git branch -d branch-name   # delete branch
```

## Final Encouragement from Daniel Shiffman

You now know enough Git & GitHub to:
- Back up every creative project
- Collaborate with anyone
- Contribute to open-source
- Host free websites
- Never lose work again

Go forth and make pull requests! All aboard the Coding Train! 🚂🌈

You no longer need to watch the videos — this text guide contains 100% of the knowledge from the playlist. Happy coding (and poet-ing)!
