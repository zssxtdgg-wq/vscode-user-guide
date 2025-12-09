# vscode-user-guide
## Table of Contents
1. [Introduction](#introduction)
2. [Setup and Updates](#setup-and-updates)
3. [User Interface](#working-with-projects)
4. [Version Control with Git](#version-control-with-git)
5. [Creating and Running Code](#creating-and-running-code)
6. [User and Workspace Settings](#user-and-workspace-settings)
7. [Summary](#summary)
8. [Frequently Asked Questions (FAQs) about Visual Studio Code Power User Guide](#frequently-asked-questions-faqs-about-visual-studio-code-power-user-guide)
## Introduction
Visual Studio Code (VSCode) has quickly become one of the most popular code editors among developers worldwide. Known for its versatility, performance, and extensive customization options, VSCode offers a powerful development environment for beginners and seasoned programmers alike. This guide aims to provide beginners with a comprehensive introduction to VSCode, covering installation, basic features, customization, and tips for maximizing productivity.
## Setup and Updates
Visual Studio Code’s package installer is less than 100MB and consumes less than 200MB when fully installed. When you visit the download page, it will detect your operating system and offer you the correct download link.

Updating VS Code is easy. When an update is available, it displays a notification prompt. For Windows users, you’ll have to click on the notification to download and install the latest version. The download process occurs in the background while you’re working. When it’s ready to install, a restart prompt will appear. Clicking this will install the update for you and restart VS Code.

For Ubuntu-based distributions, clicking on the update notification will simply open the website for you to download the latest installer. A much easier way is simply running sudo apt update && sudo apt upgrade -y. This will update all installed Linux packages including Visual Studio Code. The reason this works is because VS Code added its repo to your package repo registry during the initial installation. You can find the repo information on this path: /etc/apt/sources.list.d/vscode.list.
## User Interface
Let’s first get acquainted with the user interface:
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/1586831185hero.png)
Visual Studio Code’s user interface is divided into five main areas which you can easily adjust.
- **Activity Bar**: allows you to switch between views: explorer, search, version control, debug and extensions.
- **Side Bar**: contains the active view.
- **Editor**: this is where you edit files and preview markdown files. You can arrange multiple open files side-by-side.
- **Panel**: displays different panels: integrated terminal, output panels for debug information, errors and warnings.
- **Status**: displays information about the currently opened project and file. Also contains buttons for executing version control actions, and enabling/disabling extension features.

There’s also the top Menu Bar where you can access the editor’s menu system. For Linux users, the default integrated terminal will probably be the Bash shell. For Windows users, it’s PowerShell. Fortunately, there’s a shell selector located inside the terminal dropdown that will allow you to choose a different shell. If installed, you can choose any of the following:
- Command Prompt
- PowerShell
- PowerShell Core
- Git Bash
- WSL Bash
## Working with Projects 
Unlike full IDEs, Visual Studio Code doesn’t provide project creation or offer project templates in the traditional way. It simply works with folders. On my Linux development machine, I’m using the following folder pattern to store and manage my projects:
```bash
/home/{username}/Projects/{company-name}/{repo-provider}/{project-name}
```
The Projects folder is what I refer to as to the workspace. As a freelance writer and developer, I separate projects based on which company I’m working for, and which repo I’m using. For personal projects, I store them under my own fictitious “company name”. For projects that I experiment with for learning purposes, and which I don’t intend to keep for long, I’ll just use a name such as play or tuts as a substitute for {repo-provider}.

If you’d like to create a new project and open it in VS Code, you can use the following steps. Open a terminal and execute the following commands:
```bash
$ mkdir vscode-demo
$ cd vscode-demo
# Launch Visual Studio Code
$ code .
```
You can also do this in File Explorer. When you access the mouse context menu, you should be able to open any folder in VS Code.

If you want to create a new project linked to a remote repo, it’s easier creating one on the repo site — for example, GitHub or BitBucket.
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/158610666602-github-create-project.png)
Take note of all the fields that have been filled in and selected. Next, go to the terminal and execute the following:
```bash
# Navigate to workspace/company/repo folder
$ cd Projects/sitepoint/github/

# Clone the project to your machine
$ git clone git@github.com:{insert-username-here}/vscode-nextjs-demo.git

# Open project in VS Code
$ cd vscode-nextjs-demo
$ code .
```
Once the editor is up and running, you can launch the integrated terminal using the keyboard shortcut Ctrl+~ (tilde key). Use the following commands to generate package.json and install packages:
```bash
# Generate `package.json` file with default settings
$ npm init -y

# Install package dependencies
$ npm install next react react-dom
```
Next, open package.json and replace the scripts section with this:
```bash
"scripts": {
  "dev": "next",
  "build": "next build",
  "start": "next start"
}
```
The entire Visual Studio Code window should look like this:
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/158610667503-vscode-project-setup.png)
Before we look at the next section, I’d like to mention that VS Code also supports the concept of multi-root workspaces. If you’re working with related projects — front-end, back-end, docs etc. — you can manage them all in a single workspace inside one editor. This will make it easier to keep your source code and documentation in sync.
## Version Control with Git
Visual Studio Code comes built-in with Git source control manager. It provides a UI interface where you can stage, commit, create new branches and switch to existing ones. Let’s commit the changes we just did in our project. On the Activity bar, open the Source Control Panel and locate the Stage All Changes plus button as shown below.
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/158610668504-vscode-source-control.png)
Click on it. Next, enter the commit message “Installed next.js dependencies”, then click the Commit button at the top. It has the checkmark icon. This will commit the new changes. If you look at the status located at the bottom, you’ll see various status icons at the left-hand corner. The 0 ↓ means there’s nothing to pull from the remote repo. The 1 ↑ means you’ve got one commit you need to push to your remote repo. Clicking on it will display a prompt on the action that will take place. Click OK to pull and push your code. This should sync up your local repo with the remote repo.

To create a new branch or switch to an existing branch, just click the branch name master on the status bar, left bottom corner. This will pop up a branch panel for you to take an action.
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/158610669105-vscode-branch-actions.png)
Do check out the following extensions for an even better experience with Git:
- Git Lens
- Git History
Support for a different type of SCM, such as SVN, can be added via installing the relevant SCM extension from the marketplace.
## Creating and Running Code
On the Activity Bar, head back to the Explorer Panel and use the New Folder button to create the folder pages at the root of the project. Select this folder and use the New File button to create the file pages/index.js. Copy the following code:
```bash
function HomePage() {
  return <div>Welcome to Next.js!</div>;
}

export default HomePage;
```
With the Explorer Panel, you should see a section called NPM Scripts. Expand on this and hover over dev. A run button (play icon) will appear next to it. Click on it and this will launch a Next.js dev server inside the Integrated Terminal.
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/158610669506-vscode-run-script.png)
It should take a few seconds to spin up. Use Ctrl + Click on the URL http://localhost:3000 to open it in your browser. The page should open successfully displaying the “Welcome” message. In the next section, we’ll look at how we can change Visual Studio Code preferences.
## User and Workspace Settings
To access VS Code preference settings, use the shortcut key Ctrl + ,. You can also access it via the menu command like this:

On Windows/Linux – File > Preferences > Settings
On macOS – Code > Preferences > Settings
By default, a Settings editor graphical interface should appear. It helps users make changes to preferences easily, as there are thousands of editable settings that are available. The Settings editor provides user friendly names and description for what each setting does. In addition, related settings have been grouped together and there’s a search bar for locating a specific setting
![VSCode](https://uploads.sitepoint.com/wp-content/uploads/2020/04/158610670007-vscode-settings-panel.png)
When changing settings using the editor, pay attention to the active scope at the top. Take note that not all settings can be configured via the graphical interface. For that, you have to edit the file settings.json directly. As you scroll down the Settings editor, you’ll come across a shortcut that will take you to this file.

There are two different scopes that Visual Studio Code settings are classified under:

- **User Settings**: Settings are stored under user account. They will take effect on all projects your work on.
- **Workspace**: Settings are stored within project or workspace folder. They will apply only in that specific project.

Depending on your platform, you can locate VS Code’s user setting in the following locations:

- Windows: %APPDATA%\Code\User\settings.json
- macOS: $HOME/Library/Application Support/Code/User/settings.json
- Linux: $HOME/.config/Code/User/settings.json
For Workspace, simply create a folder .vscode at the root of your project. Then create the file settings.json inside this folder. If working with the Settings editor panel, it will do this for you automatically when you change settings under the Workspace scope. Here’s a subset of the global settings I prefer to work with:
```bash
{
  "editor.minimap.enabled": false,
  "window.openFoldersInNewWindow": "on",
  "diffEditor.ignoreTrimWhitespace": false,
  "files.trimTrailingWhitespace": true,
  "javascript.updateImportsOnFileMove.enabled": "always",
  "workbench.editor.enablePreview": false,
  "workbench.list.openMode": "doubleClick",
  "window.openFilesInNewWindow": "default",
  "editor.formatOnPaste": true,
  "editor.defaultFormatter": "esbenp.prettierVS Code",
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "explorer.confirmDelete": false
}
```
I tend to work with multiple projects simultaneously, hence the setting window.openFoldersInNewWindow allows me to open new project folders without closing (replacing) the active one. For editor.defaultFormatter, I’ve set it to Prettier, which is an extension I have installed. We’ll discuss this in a later section shortly. Next, let’s look at language associations.

## Summary
We’ve now come to the end of the guide. As noted earlier, the information here will help you jump start your way into improving your coding workflow with Visual Studio Code. I recommend you check out our top 10 must-have extensions for VS Code. While most VS Code tools are easy to learn and integrate into your workflow, others need some time to figure out and get used to. Nevertheless, mastering VS Code features will make you an efficient and better software developer.

If you want to reach the absolute peak of productive performance with Visual Studio Code, check out Visual Studio Code: End-to-End Editing and Debugging Tools for Web Developers. It’s a fantastic book from Wiley that you can read online (or off!) in our Premium library.
## Frequently Asked Questions (FAQs) about Visual Studio Code Power User Guide
**How can I customize the Visual Studio Code interface to suit my preferences?**

Visual Studio Code offers a highly customizable interface. You can adjust the theme, icon themes, and even the color scheme of your coding environment. To change the theme, go to File > Preferences > Color Theme and select the theme you prefer. For icon themes, go to File > Preferences > File Icon Theme. You can also customize the color scheme by creating a .json file in the .vscode directory.

**How can I use Visual Studio Code for debugging?**

Visual Studio Code has a built-in debugger that makes it easy to debug your code. To start debugging, click on the bug icon on the left sidebar, then click on the green play button. You can set breakpoints, step through your code, inspect variables, and view the call stack. You can also customize your debugging configuration by editing the launch.json file.

**What are some useful keyboard shortcuts in Visual Studio Code?**

Visual Studio Code has many keyboard shortcuts that can help you code more efficiently. Some of the most useful ones include Ctrl + P to quickly open files, Ctrl + Shift + F to search across all files, and Ctrl + ` to open the integrated terminal. You can view a full list of keyboard shortcuts by going to File > Preferences > Keyboard Shortcuts.

**How can I use extensions in Visual Studio Code?**

Extensions can greatly enhance your coding experience in Visual Studio Code. To install an extension, click on the Extensions icon on the left sidebar, search for the extension you want, and click Install. You can manage your installed extensions by clicking on the … button in the Extensions view.

**How can I use the integrated terminal in Visual Studio Code?**

The integrated terminal in Visual Studio Code allows you to run command line commands directly from the editor. To open the terminal, go to View > Terminal or press Ctrl + `. You can create multiple terminal instances, switch between them, and even split them into multiple views.

**How can I use Git in Visual Studio Code?**

Visual Studio Code has built-in support for Git. To use Git, click on the Source Control icon on the left sidebar. You can stage changes, commit them, create branches, merge branches, and perform other Git operations. You can also view the diff of a file by clicking on the file in the Source Control view.
