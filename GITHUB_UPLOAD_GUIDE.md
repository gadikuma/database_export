# Guide: Uploading Database Exports to GitHub

Since Git is not installed on your system, here are several methods to upload these files to GitHub:

---

## Method 1: GitHub Web Interface (Easiest - No Git Required)

### Step 1: Create a New Repository
1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon in the top right → **"New repository"**
3. Repository settings:
   - **Name**: `database-exports` (or your preferred name)
   - **Description**: "CSV exports from DB2 and SQL Server databases for Intelligent Query Agent"
   - **Visibility**: Choose Public or Private
   - **Initialize**: Do NOT check "Add a README file" (we already have one)
4. Click **"Create repository"**

### Step 2: Upload Files via Web Interface
1. On the repository page, click **"uploading an existing file"** link
2. Drag and drop the entire `database_exports` folder OR:
   - Click **"choose your files"**
   - Navigate to: `c:/Users/GadiKumar/Videos/HD Movie Maker/Screen Recorder Project/database_exports`
   - Select all files and folders (Ctrl+A)
   - Click Open

3. Add commit message: "Initial commit: Database exports with sample data"
4. Click **"Commit changes"**

**Note**: GitHub web interface has a 100 file limit and 25MB per file limit. Our files are well within these limits.

---

## Method 2: GitHub Desktop (Recommended - User Friendly)

### Step 1: Install GitHub Desktop
1. Download from: https://desktop.github.com/
2. Install and sign in with your GitHub account

### Step 2: Create Repository
1. Open GitHub Desktop
2. Click **File** → **New Repository**
3. Settings:
   - **Name**: `database-exports`
   - **Local Path**: `c:/Users/GadiKumar/Videos/HD Movie Maker/Screen Recorder Project`
   - **Initialize with README**: Uncheck (we have one)
4. Click **"Create Repository"**

### Step 3: Copy Files
1. Copy all contents from `database_exports` folder
2. Paste into the new repository folder created by GitHub Desktop

### Step 4: Commit and Push
1. GitHub Desktop will show all new files
2. Add commit message: "Initial commit: Database exports"
3. Click **"Commit to main"**
4. Click **"Publish repository"**
5. Choose visibility (Public/Private)
6. Click **"Publish Repository"**

---

## Method 3: Install Git and Use Command Line

### Step 1: Install Git
1. Download Git for Windows: https://git-scm.com/download/win
2. Run installer with default settings
3. Restart your terminal/PowerShell

### Step 2: Configure Git (First Time Only)
```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Step 3: Initialize and Push Repository
```powershell
# Navigate to the database_exports folder
cd "c:/Users/GadiKumar/Videos/HD Movie Maker/Screen Recorder Project/database_exports"

# Initialize Git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Database exports with sample data"

# Create repository on GitHub first, then:
git remote add origin https://github.com/YOUR_USERNAME/database-exports.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Method 4: VS Code Source Control (If Git is Installed)

### Step 1: Install Git (see Method 3, Step 1)

### Step 2: Use VS Code
1. Open the `database_exports` folder in VS Code
2. Click the **Source Control** icon (left sidebar)
3. Click **"Initialize Repository"**
4. Stage all changes (click **+** next to "Changes")
5. Enter commit message: "Initial commit: Database exports"
6. Click **✓ Commit**
7. Click **"Publish Branch"**
8. Choose repository name and visibility
9. Authenticate with GitHub if prompted

---

## Method 5: Compress and Upload

### If Files Are Too Large for Web Upload:

1. **Compress the folder**:
   ```powershell
   Compress-Archive -Path "database_exports" -DestinationPath "database_exports.zip"
   ```

2. **Upload to GitHub**:
   - Create new repository on GitHub
   - Upload the ZIP file
   - Add instructions in README to extract

3. **Or use GitHub Releases**:
   - Create repository
   - Go to **Releases** → **Create a new release**
   - Upload ZIP as release asset

---

## Recommended Approach for You

**I recommend Method 1 (GitHub Web Interface)** because:
- ✅ No software installation required
- ✅ Simple drag-and-drop
- ✅ Works immediately
- ✅ Our files are small enough (< 1MB total)

**Alternative: Method 2 (GitHub Desktop)** if you plan to update files frequently:
- ✅ User-friendly GUI
- ✅ Easy to sync changes
- ✅ No command line needed

---

## After Upload - Getting the Repository URL

Once uploaded, your repository URL will be:
```
https://github.com/YOUR_USERNAME/database-exports
```

### To Access CSV Files Directly:
```
https://raw.githubusercontent.com/YOUR_USERNAME/database-exports/main/db2_exports/customers.csv
https://raw.githubusercontent.com/YOUR_USERNAME/database-exports/main/sqlserver_exports/orders.csv
```

---

## Using with ICA Agent

Once uploaded, configure your ICA Agent with:

**Repository URL**: `https://github.com/YOUR_USERNAME/database-exports`

**DB2 Files Location**: `https://raw.githubusercontent.com/YOUR_USERNAME/database-exports/main/db2_exports/`

**SQL Server Files Location**: `https://raw.githubusercontent.com/YOUR_USERNAME/database-exports/main/sqlserver_exports/`

**Metadata**: `https://raw.githubusercontent.com/YOUR_USERNAME/database-exports/main/metadata.json`

---

## Need Help?

If you encounter any issues:
1. Check GitHub's upload limits (100 files, 25MB per file)
2. Ensure you're signed into GitHub
3. Try a different browser if web upload fails
4. Contact me for assistance

---

**Current Location of Files**: 
`c:/Users/GadiKumar/Videos/HD Movie Maker/Screen Recorder Project/database_exports/`

**Total Files**: 22 (20 CSV files + metadata.json + README.md)
**Total Size**: < 1MB (well within GitHub limits)