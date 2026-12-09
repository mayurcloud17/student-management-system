\# Student Management System



\## Experiment: Branch Merging, Pushing and Pulling Changes in Git



\### Aim

To perform branch merging, pushing and pulling changes using Git and GitHub.



\### Description

This project demonstrates basic Git version control operations using a GitHub repository. A development branch is created to add student details, and changes are integrated into the main branch.



\### Tools Used

\- Git

\- GitHub

\- Git Bash

\- Visual Studio Code (optional)



\### Files in the Project

\- `students.txt` – Contains student details.

\- `README.md` – Contains project information and practical steps.



\### Steps Performed



1\. Created a repository named `student-management-system` on GitHub.

2\. Cloned the repository to the local system.

3\. Created a new branch named `development`.

4\. Created a file named `students.txt` and added student details.

5\. Added and committed the changes.

6\. Pushed the development branch to GitHub.

7\. Switched to the `main` branch.

8\. Merged the development branch into the main branch.

9\. Pushed the updated main branch to GitHub.

10\. Pulled the latest changes using the Git pull command.

11\. Displayed the commit history.

12\. Deleted the merged development branch from the local and remote repositories.



\### Important Git Commands



```bash

git clone <repository-url>

git checkout -b development

git add students.txt

git commit -m "Added student details"

git push -u origin development

git switch main

git merge development

git push origin main

git pull origin main

git log --oneline

git branch -d development

git push origin --delete development

git branch -a

```



\### Output



Successfully performed Git branch creation, merging, pushing and pulling operations. The development branch was deleted after merging its changes into the main branch.



\### Conclusion



Successfully learned and implemented Git branching, merging, pushing, pulling and commit history management using Git and GitHub.

