# fb-clone-website

This is a Facebook website clone built while following a Git tutorial. The repository serves as a hands-on sandbox for practicing everyday Git and GitHub workflows alongside front-end page layout.

## About This Project

The project recreates the look and feel of a Facebook web page while keeping the repository setup simple and beginner-friendly. It focuses on learning how code moves from a local folder to a remote GitHub repository.

## What This Repo Practices

- Initializing and cloning repositories in Git Bash
- Staging changes and writing clear commit messages
- Checking remote connections with `git remote -v`
- Syncing updates between a local machine and GitHub (`git pull` and `git push`)
- Ignoring local or temporary files with `.gitignore`

## Project Structure

- `.gitignore` — Specifies files and folders Git should not track
- `README.md` — Project overview and setup instructions

## Getting Started

1. Clone the repository in Git Bash (using a shallow clone for a fast download):

   ```bash
   git clone --depth 1 https://github.com
   ```

2. Move into the project folder:

   ```bash
   cd fb-clone-website
   ```

3. Confirm the connected GitHub URL:

   ```bash
   git remote -v
   ```

## Next Steps

- Add the HTML, CSS, and JavaScript files for the page layout
- Practice creating a feature branch before editing files
- Open a pull request on GitHub to merge new changes into `main`
