# Kapish
#!/usr/bin/env python3
"""
GitHub Repository Setup Script for Kapish
Email: kapishbh@outlook.com
"""

import os
import sys
import subprocess
from datetime import datetime
from pathlib import Path

class GitLabSetup:
    def __init__(self):
        self.author = "Kapish"
        self.email = "kapishbh@outlook.com"
        self.github_username = "Kapish"  # Change this to your actual GitHub username
        self.repo_name = "kapish-git-lab"
        self.project_path = Path.cwd() / self.repo_name
        
    def create_directory(self):
        """Create the project directory"""
        print(f"Creating project directory: {self.repo_name}")
        
        if self.project_path.exists():
            print(f"Directory {self.repo_name} already exists. Removing...")
            import shutil
            shutil.rmtree(self.project_path)
        
        self.project_path.mkdir(exist_ok=True)
        os.chdir(self.project_path)
        print(f"Working in: {self.project_path}")
        
    def create_files(self):
        """Create all necessary project files"""
        print("\nCreating project files...")
        
        # 1. hello.txt
        with open("hello.txt", "w") as f:
            f.write("Hello Git\n")
            f.write("This is a new line from Kapish\n")
        
        # 2. .gitattributes
        with open(".gitattributes", "w") as f:
            f.write("# Auto detect text files and perform LF normalization\n")
            f.write("* text=auto\n\n")
            f.write("# Binary files\n")
            f.write("*.jpg binary\n")
            f.write("*.png binary\n")
            f.write("*.pdf binary\n")
            f.write("*.zip binary\n\n")
            f.write("# Ensure shell scripts have LF line endings\n")
            f.write("*.sh text eol=lf\n")
        
        # 3. README.md
        readme_content = f"""# Git Lab Experiment - {self.author}

## Author Information
- **Name:** {self.author}
- **Email:** {self.email}
- **GitHub:** https://github.com/{self.github_username}
- **Repository:** https://github.com/{self.github_username}/{self.repo_name}
- **Date:** {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}

## Project Description
This repository demonstrates Git version control workflow for Lab Experiment 5.

## Files Created
1. `hello.txt` - Sample text file with Git greeting
2. `.gitattributes` - Git configuration for line ending normalization
3. `README.md` - This documentation file
4. `git_info.py` - Python script to display repository information
5. `setup.py` - Python setup script
6. `.gitignore` - Git ignore file

## Git Commands Demonstrated
```bash
# Configuration
git config --global user.name "{self.author}"
git config --global user.email "{self.email}"

# Repository Setup
git init
git add .
git commit -m "Initial commit"

# Branching and Merging
git branch new-feature
git checkout new-feature
git checkout main
git merge new-feature

# GitHub Integration
git remote add origin https://github.com/{self.github_username}/{self.repo_name}.git
git push -u origin main
