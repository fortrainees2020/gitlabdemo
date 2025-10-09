#  Integrate Jira with GitLab

# Step-by-step guide to integrate your Jira project (todo1) with GitLab so that commits, branches, and merge requests in GitLab automatically link back to Jira issues.
 
Prerequisites
1.	You have admin access to your Jira Cloud project (todo1) and GitLab project.
2.	Your Jira project key (e.g., TODO1) — shown in your issue IDs like TODO1-23.
3.	Your GitLab repository already exists and is accessible.
 
### Step 1: Enable Jira–GitLab Integration in Jira
1.	Log in to Jira Cloud.
2.	Go to Apps → Explore more apps (top navigation).
3.	Search for “GitLab for Jira”.
4.	Click Install → select your todo1 project if prompted.
5.	Once installed, go to:
o	Jira Settings → Apps → GitLab
o	Click Get Started.
 
### Step 2: Connect Jira to GitLab
1.	On the GitLab for Jira screen in Jira:
o	Click Connect GitLab Account.
2.	Sign in to your GitLab account (use your GitLab username/password or OAuth login).
3.	Authorize Jira to access your GitLab repositories.
4.	Choose the GitLab group/project that you want to connect (select your repo where the code for todo1 lives).
5.	Save the configuration.
Now Jira knows about your GitLab repository.
 
### Step 3: Verify Integration in GitLab
1.	Go to your GitLab Project → Settings → Integrations.
2.	Look for Jira integration:
o	If it’s not already enabled, click Add integration → Jira.
3.	Enter the details:
o	URL: https://your-domain.atlassian.net
o	Project key: TODO1
o	Username / Email: your Jira email.
o	API Token: generate one at https://id.atlassian.com/manage-profile/security/api-tokens.
4.	Click Save changes.
 This ensures GitLab can push activity info (like commits and MR titles) back to Jira.
 
### Step 4: Link Commits, Branches & MRs to Jira Issues
•	In your Git workflow, always reference the Jira issue key in branch names, commit messages, or merge request titles.
👉 Examples:
# Create a branch linked to issue TODO1-12
git checkout -b feature/TODO1-12-add-login

# Commit changes
git commit -m "TODO1-12: Added login API controller"

# Push branch
git push origin feature/TODO1-12-add-login
👉 In Merge Requests:
•	Use titles like:
TODO1-12: Implement login page
 Jira will automatically detect the issue key (TODO1-12) and show the commit/MR details inside the issue.
 
## Step 5: Validate in Jira
1.	Open any Jira issue (e.g., TODO1-12).
2.	Scroll down to the Development panel → you should see:
o	Branches
o	Commits
o	Merge Requests
3.	If you don’t see it, click Refresh or check your integration settings.
 
Optional: Automate Workflow
•	You can configure Smart Commits to transition Jira issues automatically:
git commit -m "TODO1-15 #in-progress Fixed validation bug"
git commit -m "TODO1-15 #close Added final tests"
•	Supported commands: #comment, #close, #done, etc.


## Lab: Create Jira Issue → Create Git Branch → Commit & Push with Jira ID → View Linkage in Jira
 
 Prerequisites
1.	You have:
o	A Jira Cloud project (e.g., https://your-domain.atlassian.net)
o	A GitLab repository
o	The Jira GitLab integration app installed (from GitLab → Settings → Integrations → Jira)
2.	You are logged in to both Jira and GitLab.
 
### Step 1: Create a Jira Issue
1.	Log in to Jira → open your project (e.g., Todo1).
2.	Click Create Issue.
3.	Fill the fields:
o	Project: Todo1
o	Issue Type: Task
o	Summary: Implement login feature
o	Description: Develop login module using Angular and integrate API
4.	Click Create.
5.	Note the Issue Key, e.g. TDA-101.
 
### Step 2: Create a Git Branch with Jira Issue Key
In your terminal (local Git repo):
# Move to your repo folder
cd ~/gitlabdemo

# Create a new branch containing the Jira issue key
git checkout -b feature/TDA-101-login
🔹 The issue key (TDA-101) must appear in the branch name for Jira to link it automatically.
 
### Step 3: Commit Changes Using Jira Issue Key
Make some edits (e.g., update login.component.ts), then:
git add .
git commit -m "TDA-101: Implemented login form and validation"
git push -u origin feature/TDA-101-login
🔹 Jira uses the issue key in the commit message (TDA-101) to create linkage automatically.
 
### Step 4: Verify Linkage in Jira
1.	Open Jira → Go to your issue (TDA-101).
2.	Look at the Development Panel (usually appears on the right or bottom of the issue view).
3.	You should now see:
o	Branch: feature/TDA-101-login
o	Commit: TDA-101: Implemented login form...
 
### Step 5: (Optional) Merge Request & Track Progress
In GitLab:
# Create a merge request
•	Title: TDA-101: Merge login feature
•	Target branch: main
In Jira → issue TDA-101 → you’ll now see:
•	Merge Request link
•	Branch and commit info
•	Build/pipeline status (if CI is enabled)
 
 Outcome
You’ve successfully:
•	Created a Jira task
•	Linked a Git branch and commits
•	Verified integration via Jira’s Development panel
