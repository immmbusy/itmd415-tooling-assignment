
### Part 3 - Initial Git Configuration (One-Time Setup)

``` bash 
git config --global user.name "Your name"
git config --global user.email "Your email"
git config --list 
```
![Git Configuration](./screenshots/gitconfig.png "image output of git config user.name and user.email and list")

### Part 4 - Generate an SSH Key Pair (Ed25519)
 
 ``` bash 
 We will authenticate to GitHub using an SSH key pair. Run the following command from PowerShell (Windows) or Terminal (macOS/Linux):

ssh-keygen -t ed25519
When prompted for the file name, use a descriptive name (no spaces). Examples:

Windows example: C:\Users\YOURUSERNAME\.ssh\id_ed25519_itmd415_github
macOS/Linux example: ~/.ssh/id_ed25519_itmd415_github
When prompted for a passphrase, follow instructor guidance. (If leaving it blank, press ENTER twice.)

Never submit your private key. The private key is the file without the .pub extension and must remain private on your computer.
``` 

### Part 5 — Copy Your Public Key (What You Submit to the Instructor)

``` bash 
# Windows
type C:\Users\YOURUSERNAME\.ssh\id_ed25519_itmd415_github.pub

# macOS/Linux
cat ~/.ssh/id_ed25519_itmd415_github.pub
```

![Generate SSH Key](./screenshots/ssh%20key%20pair.png "image output successfully generated ssh key public key")

### Part 7 — Create or Update Your SSH Config File

``` bash 
Create a file named config inside your .ssh folder:

Windows: C:\Users\YOURUSERNAME\.ssh\config
macOS/Linux: ~/.ssh/config
Paste and adjust the following (update the IdentityFile path to your private key):

# GitHub SSH config for course repository access
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_itmd415_github
Windows note: You may also use a full Windows path for IdentityFile, e.g. C:/Users/YOURUSERNAME/.ssh/id_ed25519_itmd415_github.
```
### Part 8 — Test SSH Authentication to GitHub

``` bash
ssh -T git@github.com
If successful, you should see a message indicating you have authenticated to GitHub.
```

![SSH Authentication to Github](./screenshots/github%20connected.png "image output showing ssh successfully connecting to github")

### Part 9 — Clone Your Private Repository (Local Copy)

Choose a consistent location for course work (avoid Desktop; avoid cloud-synced folders like OneDrive/iCloud for the repo itself). No spaces in folder names.

``` bash 
# Example (adjust folder name and repo URL)
cd Documents
mkdir itmd-415
cd itmd-415

# Clone using the SSH URL from your GitHub repo page
git clone git@github.com:illinoistech-itm/YOUR-REPO-NAME.git

cd YOUR-REPO-NAME
git status
ls
```
![Clone Private Repository](./screenshots/clone%20github%20repo.png "image output of clone itmd-415 repository")

### Part 10 — Verify Required Tool Versions

``` bash 
In your repository, create the file docs/tooling/versions.md and paste the output of each command below. Also add screenshots to docs/tooling/screenshots/ showing successful output.

git --version
ssh -V
java -version
javac -version
mysql --version (and/or MySQL Workbench “About” screenshot)
asadmin version (from your Payara installation)
```
``` bash
git --version
```

![Git Version](./screenshots/git--version.png "image output git --version")

``` bash 
ssh -V
```

![SSH Version](./screenshots/ssh--version.png "image output ssh --version")

``` bash 
java --version 
```

![Java Version](./screenshots/java-version.png "image output java --version")

``` bash 
javac --version
```

![Javac Version](./screenshots/javac-version.png "image output javac --version")

``` bash 
mysql --version
```

![MYSQL Version](./screenshots/mysql--version.png "image output mysql --version")

``` bash 
asadmin version
```

![Payara Installation](./screenshots/asadmin%20version.png "image output asadmin version")

### Part 11 — IntelliJ Setup + Verify Bundled Maven
Open IntelliJ IDEA.
Select Open and choose your cloned repository folder (the repo root).
Go to Settings/Preferences → Build, Execution, Deployment → Build Tools → Maven.
Confirm the Maven home path is set to Bundled (Maven 3.x).
Take a screenshot showing the Maven home path selection and place it in docs/tooling/screenshots/.

![IntelliJ Setup](./screenshots/maven%20.png "image output verifying the bundled is set to Maven 3.x")

### Part 12 — Oh My Git! Tutorial (Git Skills Practice)
Complete the Oh My Git! tutorial and include screenshots showing completion of multiple sections.

![Oh My Git!](./screenshots/ohmygit-completion1.0.png "image showing completion of several oh my git practice")