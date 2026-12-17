# 7. Save your code with GitHub

GitHub keeps your robot code safe in the cloud and saves a history of every change. You can
keep working on your code after the workshop, on any computer.

Your facilitator may give you a **template repository**: a ready-made WPILib XRP project
for this workshop. You make your own copy of it and work in that.

<!-- Facilitators: replace TEMPLATE_URL below with your template repo, e.g.
     https://github.com/bb-frc-workshops/xrp-workshop-template -->

## What you need

- [ ] A free [GitHub account](https://github.com/signup). Ask an adult if you're under 13;
      GitHub accounts require you to be at least 13.
- [ ] **Git** installed on your laptop:
    - **Windows**: install [Git for Windows](https://git-scm.com/download/win) and accept the
      default options.
    - **macOS**: run `git --version` in Terminal. If Git isn't installed, macOS offers to
      install it.
    - **Linux**: install the `git` package.

    Restart WPILib VS Code after installing Git.

## Step 1: Make your own copy of the template

1. Open the template repository: **TEMPLATE_URL**
2. Click the green **Use this template** button, then **Create a new repository**.
3. Pick **your account** as the owner and give the repository a name, such as `my-xrp`.
4. Choose **Public** or **Private**. Either works.
5. Click **Create repository**.

You now have your own repository on GitHub. Changes you make there won't affect anyone else.

!!! question "Fork or template?"
    Use **Use this template**, not **Fork**. A template copy is fully yours. It starts with a
    clean history and isn't linked back to the workshop repository, so you can't accidentally
    send changes back to it.

## Step 2: Clone it to your laptop

"Cloning" downloads the repository to your laptop so you can work on it.

1. On your new repository's page, click the green **Code** button and copy the **HTTPS** URL.
2. In **WPILib VS Code**, press ++ctrl+shift+p++ and run **Git: Clone**.
3. Paste the URL and press ++enter++.
4. Pick a folder to save it in, such as `Documents/XRP`.
5. When VS Code asks, click **Open**.
6. If asked to sign in to GitHub, follow the browser prompts and allow access.

Now [connect to your robot](reference-example.md#connect-to-your-robot) and run the code.

## Step 3: Save your changes (commit and push)

Each time you get something working, save a snapshot:

1. Click the **Source Control** icon in the left sidebar. It looks like a branching line.
   Changed files are listed there.
2. Type a short message saying what you changed, for example `Make the arm go to 120 degrees`.
3. Click **Commit**. If VS Code asks whether to stage all changes, click **Yes** (or
   **Always**).
4. Click **Sync Changes** (or **Push**) to upload the commit to GitHub.

Refresh your repository page on GitHub to see your change.

!!! tip "Commit early, commit often"
    Commit every time something works. If you break the code later, you can always get back
    to the last working version.

??? note "Git asks for my name and email"
    The first time you commit, Git may ask who you are. Run these in the VS Code terminal
    (**Terminal → New Terminal**), using the email from your GitHub account or GitHub's
    private `noreply` address:

    ```sh
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    ```

## Working on another computer

On a different computer, follow [Step 2](#step-2-clone-it-to-your-laptop) to clone the
repository again. If you already have a copy, click **Sync Changes** in **Source Control**
to download your latest work before you start.

## No GitHub account?

You can still take your code home without an account:

- **To get the template**: on the template's page, click **Code → Download ZIP**, unzip it,
  and open the folder in WPILib VS Code with **File → Open Folder**.
- **To keep your work**: copy your project folder to a USB stick or cloud drive. Delete the
  `build` folder first; it's large and WPILib recreates it.
