# How to Install Node.js on Windows

## Method 1: Official Installer (Recommended)

### Step 1: Download Node.js
1. Go to the official Node.js website: **https://nodejs.org/**
2. You'll see two download buttons:
   - **LTS** (Long Term Support) - Recommended for most users
   - **Current** - Latest features (may be less stable)
3. **Click the LTS button** to download the Windows installer
4. The file will be named something like: `node-v20.x.x-x64.msi`

### Step 2: Run the Installer
1. Double-click the downloaded `.msi` file
2. Click **"Next"** on the welcome screen
3. Accept the license agreement and click **"Next"**
4. Choose installation location (default is fine) and click **"Next"**
5. **IMPORTANT**: Make sure "Add to PATH" is checked (it should be by default)
6. Click **"Next"** through the remaining screens
7. Click **"Install"** (you may need to allow administrator permissions)
8. Wait for installation to complete
9. Click **"Finish"**

### Step 3: Verify Installation
1. **Close ALL open terminals/PowerShell windows**
2. Open a **NEW** PowerShell window
3. Type these commands and press Enter:
   ```powershell
   node --version
   npm --version
   ```
4. You should see version numbers like:
   ```
   v20.11.0
   10.2.4
   ```

### Step 4: Restart Your Computer (Optional but Recommended)
- Restart your computer to ensure all PATH variables are updated
- This ensures Node.js works in all applications

---

## Method 2: Using Chocolatey (If you have it)

If you have Chocolatey package manager installed:
```powershell
choco install nodejs-lts
```

---

## Method 3: Using Winget (Windows 10/11)

Open PowerShell and run:
```powershell
winget install OpenJS.NodeJS.LTS
```

---

## Troubleshooting

### ❌ "node is not recognized" after installation
**Solution:**
1. Restart your computer
2. Close ALL terminal windows and open a new one
3. If still not working, check PATH:
   - Search "Environment Variables" in Windows
   - Edit "Path" variable
   - Add: `C:\Program Files\nodejs\`
   - Restart computer

### ❌ Installation fails
**Solution:**
- Run installer as Administrator (Right-click → Run as administrator)
- Disable antivirus temporarily
- Check if you have enough disk space

### ❌ npm is not recognized
**Solution:**
- Node.js installer includes npm automatically
- If missing, reinstall Node.js
- Make sure "npm package manager" option is checked during installation

---

## After Installation

Once Node.js is installed, you can:

1. **Navigate to your project folder:**
   ```powershell
   cd "C:\Users\Bharadwaj_varma\Downloads\priject1"
   ```

2. **Install project dependencies:**
   ```powershell
   npm install
   ```

3. **Start the development server:**
   ```powershell
   npm run dev
   ```

4. **Open browser to:**
   ```
   http://localhost:5173
   ```

---

## Quick Download Links

- **LTS Version (Recommended):** https://nodejs.org/en/download/
- **Direct Download (64-bit Windows):** https://nodejs.org/dist/v20.11.0/node-v20.11.0-x64.msi
  (Version number may be different - always check the official site for latest)

---

## What Gets Installed?

- **Node.js** - JavaScript runtime
- **npm** - Node Package Manager (comes with Node.js)
- **npx** - Package runner (comes with Node.js)

All three are installed together automatically!
