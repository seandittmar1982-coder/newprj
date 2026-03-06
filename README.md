# newprj.sh

An interactive GitHub repository manager for reviewing, maintaining, and cleaning up your GitHub repositories.

## Features

- 📋 **Interactive Repository Browser** - Browse all your GitHub repositories with an interactive fuzzy finder
- 🏷️ **Repository Info Display** - View key metrics including language, star count, description, and last push date
- 🗑️ **Repository Management** - Keep, delete, or archive repositories directly from the CLI
- 📖 **README Preview** - Automatically display and review repository READMEs with syntax highlighting
- ⏱️ **Review Tracking** - Track when you last reviewed each repository
- 💾 **Persistent State** - Save review history for future reference

## Prerequisites

This tool requires the following to be installed:

- `bash` - Shell interpreter
- `curl` - For API requests
- `jq` - JSON query utility
- `fzf` - Fuzzy finder for interactive selection
- `bat` - Syntax highlighting for README display
- `git` - Version control (optional, but recommended)

## Installation

1. Clone or download this repository:

```bash
git clone https://github.com/your-username/newprj.sh.git
cd newprj.sh
```

2. Make the script executable:

```bash
chmod +x newprj.sh
```

3. Set up your GitHub token (required):

```bash
export GITHUB_TOKEN="your_github_personal_access_token_here"
```

You can generate a token at: https://github.com/settings/tokens

4. (Optional) Add to your PATH for easy access:

```bash
cp newprj.sh ~/bin/newprj  # or any directory in your PATH
```

## Usage

Run the script:

```bash
./newprj.sh
```

Or if added to PATH:

```bash
newprj
```

## Workflow

1. **Select a Repository** - Use fuzzy find to search and select a repository from your list
2. **Review Information** - View repository details including language, stars, description, and last push
3. **Preview README** - The README.md is automatically displayed with syntax highlighting (if available)
4. **Choose Action** - Select one of the available actions (see below)

## Actions

When reviewing a repository, you have the following options:

| Key | Action      | Description                                              |
| --- | ----------- | -------------------------------------------------------- |
| `k` | Keep        | Mark the repository and move to the next one             |
| `d` | Delete      | Permanently delete the repository (⚠️ NO confirmation)   |
| `a` | Archive     | Archive the repository (still accessible, but read-only) |
| `r` | View README | Display the repository README with syntax highlighting   |
| `q` | Quit        | Exit the script                                          |

## Review History

The script maintains a review history in `~/.github_repo_cleaner_state`, tracking when you last reviewed each repository. This helps you identify repos that haven't been reviewed recently.

## Environment Variables

- `GITHUB_TOKEN` (required) - Your GitHub personal access token for API authentication

## Examples

```bash
# Export your token before running
export GITHUB_TOKEN="ghp_xxxxxxxxxxxxxxxxxxxx"

# Start the interactive review
./newprj.sh

# Archive a Node.js project you want to keep but not actively maintain
# Select it → press 'a' → confirm

# Delete a test repository
# Select it → press 'd' → it's gone immediately
```

## Tips

- Use `fzf`'s search to quickly find repositories by name or language
- Review READMEs before deleting to ensure you're not removing anything important
- Archive projects instead of deleting if you might need them later
- Check review history to find neglected repositories

## Troubleshooting

**"GITHUB_TOKEN is not set"**

- Set your token: `export GITHUB_TOKEN="your_token_here"`
- Make sure it has repo permissions

**"Command not found: fzf/bat/jq"**

- Install missing dependencies using your package manager:
  - macOS: `brew install fzf bat jq`
  - Ubuntu/Debian: `sudo apt-get install fzf bat jq`
  - Arch: `sudo pacman -S fzf bat jq`

**"No repositories found"**

- Make sure your GitHub token has the correct permissions
- Verify you have public repositories on your GitHub account

## License

MIT
