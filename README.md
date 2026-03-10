# How to Push a Local Repository to GitHub

Follow these simple steps to initialize a local directory and push it to a new GitHub repository:

### 📌 Step 1: Create a GitHub Repository
Go to GitHub and create a new repository. **Note: Do NOT check the box to initialize it with a README file.**

### 📌 Step 2: Open Git Bash
Open Git Bash and navigate to the correct folder path on your local machine where you want to initialize the repository.

### 📌 Step 3: Execute Git Commands
Run the following commands in your terminal sequentially:

```bash
# 1. Initialize an empty Git repository
git init

# 2. Create a new README.md file
touch README.md

# 3. Add the README file to the staging area
git add README.md

# 4. Commit the changes
git commit -m "add README file"

# 5. Rename the default branch to 'main'
git branch -M main

# 6. Link your local repository to the remote GitHub repository
# (Replace the URL below with your actual GitHub repository link)
git remote add origin <link_of_repository_that_you_just_did_on_GitHub_above>

# 7. Push the commit to the main branch on GitHub
git push -u origin main
