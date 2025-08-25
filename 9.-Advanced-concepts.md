# Shell Environment and Initialization

As noted in the [README](https://github.com/BrNi05/DiscOS/blob/main/README.md), shell initialization files for interactive, non-login shells (e.g. `.bashrc`, `.zshrc`) are not read.

When you use the watch module or execute a command with DiscOS, the executor script spawns a fresh, non-interactive login shell each time.

This means:

- No state is preserved between calls: working directory, variables, history, and aliases are reset. As of now, there is no workaround provided for this.

- Shell initialization files for interactive shells (e.g., `.bashrc`, `.zshrc`) are not automatically sourced, so tools or environment setups defined there (like `nvm`, `pyenv`, or custom aliases) won’t be available. However, there is a simple solution.

**Workaround**

To ensure required tools and environment variables are available regardless of shell, move the initialization to the user’s login shell config.

> ⚠️ Only copy the necessary content - do not delete it. Different shells source different files.

For example, to make `nvm`, `npm` and `node` commands available, copy the relevant initialization from `.bashrc` to `.profile`. If you use `Zsh`, then copy from `.zshrc` to `.zprofile`.

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```
After this, executing `nvm` commands with DiscOS will succeed.

> The executor script auto-detects the requesting user’s default shell, ensuring that their login shell configuration (`.profile`, `.zprofile`, etc.) is sourced automatically.