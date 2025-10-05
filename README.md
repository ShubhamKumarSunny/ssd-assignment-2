# SSD Assignment 2 - GitHub Pages Hosting

## 🌐 Live Website
Access the hosted webpages at: `https://[your-username].github.io/[repository-name]/`

### Direct Links:
- **newssd.htm**: `https://[your-username].github.io/[repository-name]/newssd.htm`
- **Index Page**: `https://[your-username].github.io/[repository-name]/`

---

## 📦 Repository Setup Instructions

Follow these steps to host your assignment on GitHub Pages:

### **Step 1: Create GitHub Repository**

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon (top right) → **"New repository"**
3. Enter repository details:
   - **Repository name**: `ssd-assignment-2` (or any name you prefer)
   - **Description**: "SSD Assignment 2 - Monsoon 2025"
   - **Visibility**: Choose **Public** (required for free GitHub Pages)
   - **DO NOT** initialize with README, .gitignore, or license
4. Click **"Create repository"**

### **Step 2: Push Your Code to GitHub**

Copy the commands from your new GitHub repository page and run them in your terminal:

```bash
cd "/Users/shubham/Desktop/SSD Assignment 2"

# Add remote repository
git remote add origin https://github.com/[YOUR-USERNAME]/[REPOSITORY-NAME].git

# Rename branch to main (GitHub's default)
git branch -M main

# Push to GitHub
git push -u origin main
```

**Replace:**
- `[YOUR-USERNAME]` with your GitHub username
- `[REPOSITORY-NAME]` with your repository name

### **Step 3: Enable GitHub Pages**

1. Go to your repository on GitHub
2. Click **"Settings"** tab (top right)
3. Scroll down to **"Pages"** in the left sidebar
4. Under **"Source"**, select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
5. Click **"Save"**
6. Wait 1-2 minutes for deployment

### **Step 4: Access Your Website**

GitHub will show you the URL (usually):
```
https://[your-username].github.io/[repository-name]/
```

**Your pages will be available at:**
- 🌟 **newssd.htm**: `https://[your-username].github.io/[repository-name]/newssd.htm`
- 🏠 **Index**: `https://[your-username].github.io/[repository-name]/`
- 📄 **Q1**: `https://[your-username].github.io/[repository-name]/Q1/Q1.html`
- 📄 **Q3**: `https://[your-username].github.io/[repository-name]/Q3/Q3.html`
- And so on...

---

## 📂 Repository Structure

```
SSD Assignment 2/
├── index.html              # Landing page with links to all assignments
├── newssd.htm             # Q2 - Transformed course webpage ⭐
├── Q1/
│   └── Q1.html           # Personal website
├── Q2/
│   └── Q2.html           # Original Q2 (same as newssd.htm)
├── Q3/
│   └── Q3.html           # Jigsaw puzzle
├── Q4/
│   └── Q4.html           # Stoplight game
├── Q5/
│   ├── Q5.html           # Data dictionary tool
│   └── test_*.json/xml   # Test data files
├── Q6/
│   ├── Q6.html           # Event tracker demo
│   └── tracker.js        # Tracker script
├── Q7/
│   └── Q7.html           # Bowling game
└── README.md             # This file
```

---

## 🎯 Assignment Requirements Checklist

- [x] Q2 transformed webpage created
- [x] Hosted as `newssd.htm` on GitHub Pages
- [x] Git repository initialized
- [x] All files committed to Git
- [x] Ready to push to GitHub

---

## 🔄 Updating Your Website

After making changes to any file:

```bash
cd "/Users/shubham/Desktop/SSD Assignment 2"

# Stage changes
git add .

# Commit changes
git commit -m "Updated [description of changes]"

# Push to GitHub
git push
```

GitHub Pages will automatically update your website within 1-2 minutes.

---

## 🛠️ Features

### newssd.htm (Q2)
- ✅ Transformed course webpage with improved design
- ✅ Theme switcher (Dark Teal & Warm Sunset)
- ✅ Responsive layout
- ✅ Bootstrap 5 styling
- ✅ Custom gradients and animations

### Event Tracker (Q6)
- ✅ Integrated in Q1, Q3, Q4, Q5, Q7
- ✅ Tracks: PAGE_VIEW, CLICK, HOVER, INPUT, SCROLL
- ✅ Console output with formatted tables
- ✅ Non-intrusive IIFE implementation

---

## 📞 Support

If you encounter issues:
1. Check GitHub Pages deployment status in repository Settings → Pages
2. Verify all files are committed: `git status`
3. Check browser console for errors (F12)
4. Ensure repository is **Public** (GitHub Pages requires this for free tier)

---

## 📅 Assignment Details

**Course**: CS6.302 Software System Development  
**Semester**: Monsoon 2025  
**Assignment**: Assignment 2  
**Date**: October 2025

---

## 📝 Notes

- The `.gitignore` file excludes `.DS_Store` and PDF files
- All HTML files include the Q6 event tracker
- Test files are included in Q5 folder for data dictionary validation
- The `index.html` serves as a beautiful landing page for all assignments

---

🎉 **Your assignment is ready to be hosted on GitHub Pages!**
