<details>
<summary><h1>How to Push a Local Repository to GitHub</h1></summary>

Follow these simple steps to initialize a local directory and push it to a new GitHub repository:

## 📌 Step 1: Create a GitHub Repository
Go to GitHub and create a new repository. **Note: Do NOT check the box to initialize it with a README file.**

## 📌 Step 2: Open Git Bash
Open Git Bash and navigate to the correct folder path on your local machine where you want to initialize the repository.

## 📌 Step 3: Execute Git Commands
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
```
</details>

---

<details>
<summary><h1>How to Clone this Repository</h1></summary>

To download a copy of this project to your local machine, follow these steps:

## 📌 Step 1: Copy the Repository Link
Go to the repository page on GitHub, click the green **Code** button, and copy the repository link (URL).

## 📌 Step 2: Open Git Bash
Open Git Bash and navigate to the correct folder path on your local machine where you want to save the project.

## 📌 Step 3: Clone and Navigate
Run the following commands to download the files and move inside the new folder:

```bash
# 1. Clone the repository
# (Replace the URL below with the actual GitHub repository link you copied above)
git clone <link_of_GitHub_Repository_that_you_need_to_clone_(the_link_you_copied_above)>

# 2. Navigate into the newly cloned repository folder
cd <name_of_the_cloned_folder>
```
</details>