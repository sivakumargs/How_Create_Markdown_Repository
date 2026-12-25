# How_Create_Markdown_Repository
Yes! You can create exactly this style in your personal GitHub repository. The screenshot shows a Markdown (.md) file displayed using GitHub's Preview mode.

The key idea is that you don't need to manually increase the heading size or decrease the text size. You use simple Markdown symbols, and GitHub automatically formats the content.

For your DevSecOps repository, you can create files such as **Docker-Setup.md, Linux-Commands.md, Jenkins-Setup.md, and Kubernetes-Setup.md,** with large Step 1, Step 2, Step 3 headings and smaller text underneath.


# 1. Understand how the screenshot is formatted

### H1 – Large heading

Use `#` before the heading.

Example: `# Step 1: Setup Linux VM`

---

### H2 – Medium heading

Use `##` before the heading.

Example: `## Step 2: Install Docker`

---

### Aa – Normal, smaller text

Write ordinary text without heading symbols.

Example: Create a Linux VM and connect using SSH.

---

### Command block

Use three backticks before and after your commands.

Example:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install docker.io -y
```

---

### Inline code

Use single backticks around commands or code.

Example: `docker --version`

---

### Bullet points

Use `-` before each item.

Example:

- Install Linux
- Configure SSH
- Install Docker

---

### Numbered list

Use numbers before each item.

Example:

1. Create an EC2 instance.
2. Connect using SSH.
3. Install Docker.

---

### Bold text

Use `**` before and after the text.

Example: **Important Note**

---

### Links

Use `[Link Text](URL)` format.

Example: [Docker Official Documentation](https://docs.docker.com/)

---

### Horizontal separator

Use three hyphens.

Example:

---



## 2. Step-by-step: Create your personal repository and file
 ### Step 1 — Create a repository on GitHub
 1. Open GitHub and sign in to your account.
 2. Click the + icon in the top-right corner and select New repository.
 3. Enter a repository name, for example DevSecOps-Learning.
 4. Add a description, such as My DevSecOps notes, Linux commands, Docker setup, and hands-on labs.
 5. Choose Public if you want others to read your notes, or Private if you want to keep them private.
 6. Select Add a README file, then click Create repository.
 ### Step 2 — Create a Markdown file
 1. Open your newly created repository.
 2. Click Add file → Create new file.
 3. In the filename box, enter Docker-Setup.md. The .md extension means Markdown.
 4. In the large editor below, type or paste the Markdown content shown in the next section.
 ### Step 3 — Write the content with large headings and smaller text
 Copy the following example into the GitHub editor. This uses the same formatting technique as the screenshot.

 ```
    # Step 1: Setup Linux VM (Amazon Linux AMI)
    
    1. Login to your AWS Cloud account.
    2. Create a Linux VM and connect to it using MobaXterm or SSH.
    
    ## Step 2: Install Docker in Amazon Linux VM
    
    Run the following commands:
    
    ```bash
    sudo yum update -y
    sudo yum install docker -y
    sudo systemctl start docker
    ```
    
    Enable Docker to start automatically:
    
    ```bash
    sudo systemctl enable docker
    ```
    
    Verify the Docker installation:
    
    ```bash
    docker --version
    sudo systemctl status docker
    ```
    
    ## Step 3: Verify Docker Installation
    
    Run a test container:
    
    ```bash
    sudo docker run hello-world
    ```
    
    If Docker is installed and running correctly, the command should display a confirmation message.
    
    ## Step 4: Important Notes
    
    - Keep your Linux system updated.
    - Avoid sharing SSH private keys.
    - Use least-privilege permissions.
    - Never commit passwords, private keys, or AWS credentials to GitHub.
    
    ## Step 5: Practice Task
    
    - [ ] Create an Amazon Linux VM.
    - [ ] Install Docker.
    - [ ] Start and enable the Docker service.
    - [ ] Verify Docker using the hello-world container.

 ```
 **Note:** These commands are for Amazon Linux versions that support yum. On newer Amazon Linux versions, use the appropriate package manager and installation instructions for your OS. Docker installation prerequisites can vary by version.
 
 ### Step 4 — Preview the formatting
 Above the editor, click **Preview.**
 
 You should see:
 - **Step 1** as a large heading.
 - The numbered instructions in normal-sized text.
 - **Step 2, Step 3, and later steps** as section headings.
 - Commands inside separate shaded code blocks, with a copy button.
 - A checklist for your practice tasks.
 This is how GitHub converts Markdown into the formatted document shown in your screenshot. 
 
 This site was built using [GitHub Pages](https://github.com/sivakumargs).
 
 GitHub Docs+1
  : [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
  , [Creating new files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files)
 
 ### Step 5 — Save the file in your repository
 Once you are satisfied with the Preview:
 1. Click **Commit changes….**
 2. Enter a commit message, for example: Add Docker setup documentation.
 3. Select the option to commit directly to the main branch, if shown.
 4. Click **Commit changes** to save the file.
 Your file is now stored in your repository. When you open Docker-Setup.md later, GitHub will display the formatted version by default. 
 GitHub Docs+1

## 3. How to create folders like docs, cheatsheets, and labs
You can create folders directly from the Create new file screen. GitHub creates a folder when you include / in the filename. 
GitHub Docs+1


For example, enter these paths in the filename box:


## 📁 Project Documentation

| File Path | Description |
|---|---|
| 📂 `docs/Docker-Setup.md` | Step-by-step installation guides |
| 📂 `cheatsheets/Linux-Commands.md` | Quick Linux command references |
| 📂 `labs/Docker-Practice.md` | Hands-on exercises and practice tasks |

### You can also use headings and descriptions instead of a table.

## 📁 Project Documentation

📂 **`docs/Docker-Setup.md`**

Step-by-step installation guides

---

📂 **`cheatsheets/Linux-Commands.md`**

Quick Linux command references

---

📂 **`labs/Docker-Practice.md`**

Hands-on exercises and practice tasks

---

Repeat the same process for each file:
 1. Open your repository.
 2. Click **Add file → Create new file.**
 3. Enter the desired path, including the folder name and /.
 4. Add your Markdown content.
 5. Preview and commit the changes.
**Important:** Git does not track empty folders on their own. Create a file inside each folder to make it appear in your repository.

## 4. Markdown heading cheat sheet
Keep this table handy when writing any DevSecOps documentation.

| **What you type** | **What GitHub displays** |
|---|---|
| `# Step 1: Setup` | <h1>Largest heading</h1> |
| `## Step 2: Install` | **Medium heading** |
| `### Step 2.1: Configure` | *Smaller heading* |
| `Normal text here.` | Regular text |
| `**Important note**` | **Bold text** |
| `` `docker --version` `` | `docker --version` |
| Three backticks around commands | Separate code block |
| `- [ ] Practice task` | - [ ] Unchecked checkbox |


## 5. What your completed repository can look like

```text
📁 DevSecOps-Learning
│
├── 📄 README.md
│
├── 📁 docs/
│   ├── 📄 Docker-Setup.md
│   ├── 📄 Jenkins-Setup.md
│   └── 📄 Kubernetes-Setup.md
│
├── 📁 cheatsheets/
│   ├── 📄 Linux-Commands.md
│   └── 📄 Git-Commands.md
│
└── 📁 labs/
    ├── 📄 Docker-Practice.md
    └── 📄 Linux-Permissions-Lab.md
```
---

```
DevSecOps-Learning/
│
├── README.md
│
├── docs/
│   ├── Docker-Setup.md
│   ├── Jenkins-Setup.md
│   └── Kubernetes-Setup.md
│
├── cheatsheets/
│   ├── Linux-Commands.md
│   └── Git-Commands.md
│
└── labs/
    ├── Docker-Practice.md
    └── Linux-Permissions-Lab.md
```
**NOTE:**
My recommendation: create the repository on GitHub first, then create your Markdown files directly in the browser while learning. Later, you can clone the repository to your local computer and edit the same files using VS Code.


For further reference, see the official GitHub guides: [Markdown formatting](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) and [creating files](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files).
