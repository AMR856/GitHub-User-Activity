markdown
# GitHub Activity Fetcher

A simple **Node.js CLI tool** that fetches and displays a GitHub user’s recent public activity using the [GitHub Events API](https://docs.github.com/en/rest/activity/events).

## ✨ Features
- 📡 Fetches the latest activity of any GitHub user.
- 📊 Categorizes events into:
  - **Push events** (counting commits per repo)
  - **Star (Watch) events**
  - **Fork events**
  - **Create events**
  - **Delete events**
- 🔗 Displays repository links for easy navigation.

## 📦 Installation

Clone the repository and install dependencies (none required, just Node.js):

```bash
git clone https://github.com/your-username/github-activity-fetcher.git
cd github-activity-fetcher
````

## 🚀 Usage

Run the script with Node.js:

```bash
node index.js
```

Then enter a GitHub username when prompted:

```
Enter GitHub username: torvalds
```

### Example Output

```
Enter GitHub username: torvalds
User torvalds:
- Pushed 3 commits to torvalds/linux
- Starred repo https://github.com/someuser/someproject
- Forked repo https://github.com/otheruser/otherrepo
- Created repo https://github.com/torvalds/newrepo
```

## 📂 Project Structure

```
.
├── index.js    # Main CLI script
└── README.md   # Documentation
```

## ⚙️ How It Works

1. Prompts the user for a GitHub username.
2. Calls the GitHub API:
   `https://api.github.com/users/<username>/events`
3. Parses the returned JSON activity feed.
4. Displays a categorized summary of the user’s recent actions.

Solution for GitHub User Activity Project **https://roadmap.sh/projects/github-user-activity**