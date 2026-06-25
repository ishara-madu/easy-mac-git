# Easy Mac Git 🚀

Easy Mac Git is a collection of smart, lightweight Bash scripts designed to simplify and automate common Git workflows on macOS. It helps you initialize repositories, automatically commit changes using Groq AI (Llama 3), and push code intelligently based on your folder structure.

---

## 🛠️ Included Scripts

### 1. `gitinit` (Repository Setup Helper)
A smart helper script to initialize your local repository and link it to GitHub.
- **Features**:
  - Checks if a Git repository is already initialized.
  - Prompts to set up a remote repository URL.
  - Safely handles re-initialization (allows removing the existing configuration and starting fresh).
- **How to use**:
  ```bash
  ./gitinit
  ```

---

### 2. `gitcommit` (AI-Powered Auto-Commit)
An automated daemon that monitors your project for file changes and automatically commits them with AI-generated commit messages.
- **Features**:
  - **Debounce Timer**: Waits for a user-defined period (default: 60s) after a change is detected to group multiple edits.
  - **AI Commit Messages**: Generates accurate, single-line commit messages using **Groq API** (`llama-3.1-8b-instant`) based on the exact file diff.
  - **Countdown UI**: Displays a live visual countdown in the terminal.
- **Requirements**:
  - Requires `jq` for parsing JSON payload data. Install via Homebrew: `brew install jq`
  - Requires a Groq API Key (loaded dynamically from the environment or a `.env` file).
- **How to use**:
  ```bash
  ./gitcommit
  ```

---

### 3. `gitpush` (Smart Branch Pushing)
An intelligent push helper that automatically deploys your project to the correct remote branch.
- **Features**:
  - **Web Folder Detection**: If the current directory is named `web`, it automatically pushes your current branch to the remote `gh-pages` branch (perfect for static hosting).
  - **Standard Folders**: For any other directory, it pushes to the remote `main` branch.
- **How to use**:
  ```bash
  ./gitpush
  ```

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have Git, `curl`, and `jq` installed on your Mac.
```bash
# Install jq if you don't have it (needed for gitcommit)
brew install jq
```

### 2. Make the scripts executable
Before running the scripts for the first time, make them executable:
```bash
chmod +x gitinit gitcommit gitpush
```

### 3. Configure Groq API Key
To use the AI auto-commit feature, create a `.env` file in the root folder of this project (or the folder where the script is installed) and add your Groq API key:
```bash
echo "GROQ_API_KEY=your_groq_api_key_here" > .env
```
*(Note: The `.env` file is listed in `.gitignore` and will never be committed to your repository.)*

---

## 🏠 Global Installation (Use from anywhere)
If you want to use these scripts globally inside any directory on your Mac, you can move them to your Home directory and set up aliases or add them to your `PATH`.

### Step 1: Move scripts to your Home folder & make them executable
Create a directory named `.easy-mac-git` in your Home folder, copy the scripts, and make them executable:
```bash
mkdir -p ~/.easy-mac-git
cp gitinit gitcommit gitpush .env ~/.easy-mac-git/
chmod +x ~/.easy-mac-git/gitinit ~/.easy-mac-git/gitcommit ~/.easy-mac-git/gitpush
```

### Step 2: Set up command aliases
Add aliases to your shell configuration (`~/.zshrc` on macOS) so you can run them using simple commands:
```bash
# Add these lines to ~/.zshrc
echo 'alias gitinit="~/.easy-mac-git/gitinit"' >> ~/.zshrc
echo 'alias gitcommit="~/.easy-mac-git/gitcommit"' >> ~/.zshrc
echo 'alias gitpush="~/.easy-mac-git/gitpush"' >> ~/.zshrc
```

### Step 3: Refresh your terminal
Apply the changes to your current terminal session:
```bash
source ~/.zshrc
```
Now, you can just type `gitinit`, `gitcommit`, or `gitpush` in **any** folder on your Mac!

---

## 📂 Project Structure
```text
easy-mac-git/
├── gitinit      # Initializes repository & sets up remotes
├── gitcommit    # Monitors changes & auto-commits using Groq AI
├── gitpush      # Smart branch routing and pushing
└── README.md    # Documentation (this file)
```
