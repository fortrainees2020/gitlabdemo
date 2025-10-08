# gitlabdemo

Push the content to Gitlab account using ssh 
GitLab: 
—————
Email: ashuaws20223@gmail.com
Username: ashujauharigitlab
Password: Vbgt67uh            123
Group name: ashujauharigitlab-group
Proejct: ashujauharigitlab-project

Create new Project -> ToDoApp-GitLab         slug: todoapp-gitlab ->public
Generate Token : glpat-Yrt32KMjR8NnEzJDwKi66G86MQp1Omlka2o0Cw.01.1214ojdmr  

glpat-QyR_RL-HyDE7LnNfRFStm286MQp1OmlkbGRjCw.01.120ze0fum


# Local Repo - ---
 Data1 % mkdir gitlabdemo 
 Data1 % cd gitlabdemo
 gitlabdemo % git config --global user.name “ashujauharigitlab"
 git config --global user.email "ashuaws20223@gmail.com"  
 gitlabdemo %   git config --global --list

 ### Create local git repo
 -  gitlabdemo %    git init
 -   gitlabdemo %    git status
 -   gitlabdemo % cat >hello.txt
 -   gitlabdemo % git add hello.txt
 -   gitlabdemo %    git commit -m “msg”
 -   git remote add origin https://gitlab.com/ashujauharigitlab/todo1.git
 -   gitlabdemo % git branch -M main
 -  gitlabdemo % git push -uf origin main # NOT COuldnot direct push to main

   ### Set up SSh Access and test access
   - .ssh % ssh-keygen -t ed25519 -C "ashuaws20223@gmail.com"
Generating public/private ed25519 key pair.
    Enter file in which to save the key (/Users/ashujauhari/.ssh/id_ed25519): gitlabsshkey
    Enter passphrase for "gitlabsshkey" (empty for no passphrase): 
    Enter same passphrase again: 
    Your identification has been saved in gitlabsshkey
    Your public key has been saved in gitlabsshkey.pub
    The key fingerprint is:
    SHA256:WtvapWtc2Q+8eemfoiwkWyDDIDpt87JN3OHR5jIHRU8 ashuaws20223@gmail.com
-  .ssh % cat gitlabsshkey.pub
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAD7RiiobKHuKCs613v1dGMcNWsC3w7p1+DWjRRxFuxo ashuaws20223@gmail.com
   -   .ssh % ssh -T git@gitlab.com
    git@gitlab.com: Permission denied (publickey).
  - .ssh % chmod 600 ~/.ssh/gitlabsshkey
  - .ssh % chmod 644 ~/.ssh/gitlabsshkey.pub
  - .ssh % cat ~/.ssh/gitlabsshkey.pub
        ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAD7RiiobKHuKCs613v1dGMcNWsC3w7p1+DWjRRxFuxo ashuaws20223@gmail.com
- .ssh % eval "$(ssh-agent -s)"
- .ssh % ssh-add ~/.ssh/gitlabsshkey                           
        Identity added: /Users/ashujauhari/.ssh/gitlabsshkey (ashuaws20223@gmail.com)
-  ssh-add -l
256 SHA256:WtvapWtc2Q+8eemfoiwkWyDDIDpt87JN3OHR5jIHRU8 ashuaws20223@gmail.com (ED25519)
   - .ssh % ls -al ~/.ssh
   - (base) ashujauhari@Ashus-MacBook-Air .ssh % chmod 600 ~/.ssh/gitlabsshkey
 - (base) ashujauhari@Ashus-MacBook-Air .ssh % chmod 644 ~/.ssh/gitlabsshkey.pub
- (base) ashujauhari@Ashus-MacBook-Air .ssh % cat ~/.ssh/gitlabsshkey.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAD7RiiobKHuKCs613v1dGMcNWsC3w7p1+DWjRRxFuxo ashuaws20223@gmail.com
- .ssh % pbcopy < ~/.ssh/gitlabsshkey.pub   (Only on Mac)
- (base) ashujauhari@Ashus-MacBook-Air .ssh % echo -e "Host gitlab.com\n  HostName gitlab.com\n  User git\n  IdentityFile ~/.ssh/gitlabsshkey\n  PreferredAuthentications publickey" >> ~/.ssh/config
(base) ashujauhari@Ashus-MacBook-Air .ssh % chmod 600 ~/.ssh/config
(base) ashujauhari@Ashus-MacBook-Air .ssh % ssh -vT git@gitlab.com


## Now content to feature-branch
- gitlabdemo % git remote set-url origin git@gitlab.com:ashujauharigitlab/todo1.git
- gitlabdemo % git remote -v
-  gitlabdemo % git checkout feature-branch
-  gitlabdemo % echo "Test SSH push" >> test.txt
-   gitlabdemo % git push -u origin feature-branch
-   Validate the Gitlab console
- 
   
