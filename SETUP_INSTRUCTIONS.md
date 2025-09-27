# Git Setup Instructions

Follow these steps to set up your portfolio project with Git and push it to GitHub:

## Step 1: Download Your Project Files

1. Download all the project files from this environment:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `.gitignore`
   - `README.md`

## Step 2: Set Up Local Git Repository

1. **Create a new folder** on your local machine for the project:
```bash
mkdir rashmi-portfolio
cd rashmi-portfolio
```

2. **Copy all downloaded files** into this folder

3. **Initialize Git repository**:
```bash
git init
```

4. **Add all files to Git**:
```bash
git add .
```

5. **Make your first commit**:
```bash
git commit -m "Initial commit: Add portfolio website with HTML, CSS, and JavaScript"
```

## Step 3: Create GitHub Repository

1. **Go to GitHub** (https://github.com)
2. **Click "New repository"** (green button)
3. **Repository name**: `rashmi-portfolio` (or your preferred name)
4. **Description**: "Personal portfolio website showcasing software development skills"
5. **Make it Public** (recommended for portfolio)
6. **Don't initialize** with README, .gitignore, or license (we already have these)
7. **Click "Create repository"**

## Step 4: Connect Local Repository to GitHub

1. **Add remote origin** (replace `yourusername` with your GitHub username):
```bash
git remote add origin https://github.com/yourusername/rashmi-portfolio.git
```

2. **Push to GitHub**:
```bash
git branch -M main
git push -u origin main
```

## Step 5: Enable GitHub Pages (Optional)

To host your portfolio for free on GitHub Pages:

1. **Go to your repository** on GitHub
2. **Click "Settings"** tab
3. **Scroll down to "Pages"** in the left sidebar
4. **Source**: Select "Deploy from a branch"
5. **Branch**: Select "main"
6. **Folder**: Select "/ (root)"
7. **Click "Save"**

Your site will be available at: `https://yourusername.github.io/rashmi-portfolio`

## Step 6: Future Updates

When you make changes to your portfolio:

1. **Add changes**:
```bash
git add .
```

2. **Commit changes**:
```bash
git commit -m "Update: describe what you changed"
```

3. **Push to GitHub**:
```bash
git push
```

## Common Git Commands

- **Check status**: `git status`
- **View commit history**: `git log --oneline`
- **Create new branch**: `git checkout -b feature-name`
- **Switch branches**: `git checkout branch-name`
- **Merge branch**: `git merge branch-name`

## Troubleshooting

### If you get authentication errors:
1. **Use Personal Access Token** instead of password
2. **Generate token**: GitHub Settings → Developer settings → Personal access tokens
3. **Use token as password** when prompted

### If you need to change remote URL:
```bash
git remote set-url origin https://github.com/yourusername/rashmi-portfolio.git
```

### If you want to clone the repository elsewhere:
```bash
git clone https://github.com/yourusername/rashmi-portfolio.git
```

## Best Practices

1. **Commit frequently** with descriptive messages
2. **Use branches** for new features
3. **Keep README updated** with project changes
4. **Add meaningful commit messages**:
   - ✅ "Add contact form validation"
   - ❌ "Update stuff"

5. **Use .gitignore** to exclude unnecessary files

## Example Workflow

```bash
# Make changes to your files
git add .
git commit -m "Add new project: E-commerce website"
git push

# Create a new feature
git checkout -b add-blog-section
# Make changes
git add .
git commit -m "Add blog section with recent posts"
git push -u origin add-blog-section

# Merge back to main
git checkout main
git merge add-blog-section
git push
```

Your portfolio is now version-controlled and hosted on GitHub! 🎉