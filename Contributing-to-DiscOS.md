**Welcome to the DiscOS project!**

Thank you for your interest in contributing. This Wiki page should help guide you through your first Issue or PR.

# The main ways to contribute

1. **Coding** - implementing features, fixing bugs
2. **Testing** - encountering bugs and reporting them
3. **Security auditing** - discover vulnerabilities and reporting them
4. **Community** - answering questions and polls on [Discussions](https://github.com/BrNi05/DiscOS/discussions) tab
5. **Feature request** - planning features that you and others user would be happy to have

## **Coding**
- In case there are unassigned issues or you would like to implement a feature / fix for a bug, you can request to work on a ticket. The first step is always to have an open issue that is in **Planned to do** state, then indicate your request as a comment (and tag me: @BrNi05).
- If you got the green light, you have a couple steps to go through:
  - You need to create (if not already) you own Discord bot. Follow the guide [here](https://github.com/BrNi05/DiscOS/wiki/Creating-your-bot).
  - Fork DiscOS to your own user account.
  - Clone your fork to your local machine.
  - Add upstream remote: `git remote add upstream https://github.com/BrNi05/DiscOS.git`.
  - Making changes:
    - Rebase your local branches against upstream `main`, so you will have the latest changes from this repo:

      ```
      git fetch --all
      git rebase upstream/main
      ```
    - Create a feature branch: `git checkout -b my-feature main`.
    - Install `nvm` and `npm`. [This](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/) tutorial can be helpful.
      - On Windows, `nvm` installer will suggest `AppData/Local/nvm` as install path, but choose `AppData/Roaming/nvm` instead.
      - Install and use the latest LTS release of Node.
      - On Windows use `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` command in VSCode terminal (that defaults to PowerShell) to use `npm` commands.
    - Set up you local project: use `npm install` and see `package.json` for additional scripts to use. Create your `.env`.
    - Code, have fun, and commit your changes to your feature branch.
      - Commits serve as logical units - group related changes together.
      - A commit message should follow this format: `<FEATURE/BUGFIX/SECURITY/DOCS/DEV/REFACTOR>: <short description>`
        - **FEATURE/BUGFIX/SECURITY**: based on the issue label.
        - **DOCS**: commenting of code, **DEV**: changes to dev tools, **REFACTOR**: code structure changes, but no addition/removal.
    - **Thoroughly test your changes locally**, maybe deploy your DiscOS fork to your server. 
    - When finished, do the rebase step again, so your PR won't conflict with upstream `main` branch.
    - Push your local feature branch to your remote fork: `git push --set-upstream origin my-feature`.
    - On GitHub, create a new PR against the upstream `main` branch.
    - Once your PR is merged, it's good to stay up-to-date:

      ```
      git fetch --all
      git checkout main
      git rebase upstream/main
      git push -u origin main
      ```
    - You can now delete your local feature branch: `git branch -d my-feature`.

## **Testing**
- DiscOS interacts closely with the host Linux system and the Discord API, while having multiple release formats, which makes automated testing challenging.
- Since DiscOS is not too large in scope, manual testing will yield great results in finding bugs.
- If you come across one, try to reproduce it (only reproducible bugs can be fixed) and collect details about the environment and context.
- Once you have these information, open a BUG ticket [here](https://github.com/BrNi05/DiscOS/issues).

## **Security auditing**
- DiscOS effectively has root privileges on the host system. Because of this, discovering and reporting vulnerabilities is especially important.
- Please check out the [Security Policy](https://github.com/BrNi05/DiscOS/security/policy) for more details and guidelines on responsible disclosure.

## **Community**
- User opinion is key for development. By answering polls [here](https://github.com/BrNi05/DiscOS/discussions/categories/polls) you can help shape the future releases of DiscOS.
- If you have a question or need community support, feel free to post it [here](https://github.com/BrNi05/DiscOS/discussions/categories/q-a).
- Important announcements will also be shared [here](https://github.com/BrNi05/DiscOS/discussions/categories/announcements).

## **Feature request**
- You are welcome to share your ideas for new features or improvements that could make DiscOS better.
- You can open a FEATURE (or a BUG) ticket [here](https://github.com/BrNi05/DiscOS/issues), but before you do, check out the relevant [guideline](https://github.com/BrNi05/DiscOS/wiki/Ticket-submission).
- The more users benefit from a feature, the higher its priority will be.
- After you submit a ticket, I will review it and may request more information, edit it, approve it and move to **Planned to do** state, or mark it as ignored.
- You can follow the development process [here](https://github.com/users/BrNi05/projects/3) and on the ticket itself.
