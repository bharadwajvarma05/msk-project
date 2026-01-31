# How to Run on Localhost

## Option 1: Quick Start (Standalone HTML - No Installation Needed)

### Method A: Using Python (if installed)
1. Open PowerShell in this folder
2. Run:
   ```powershell
   python -m http.server 8000
   ```
3. Open browser and go to: `http://localhost:8000/standalone.html`

### Method B: Using Node.js HTTP Server (if Node.js is installed)
1. Install http-server globally:
   ```powershell
   npm install -g http-server
   ```
2. Run:
   ```powershell
   http-server -p 8000
   ```
3. Open browser and go to: `http://localhost:8000/standalone.html`

### Method C: Just Open the File
- Simply double-click `standalone.html` - it will open in your browser
- Note: Some features might have limitations when opened directly (file:// protocol)

---

## Option 2: Full React Development Server (Recommended)

### Step 1: Install Node.js
1. Download Node.js from: https://nodejs.org/
2. Download the **LTS version** (Long Term Support)
3. Run the installer and follow the setup wizard
4. **IMPORTANT**: Restart your terminal/PowerShell after installation

### Step 2: Verify Installation
Open PowerShell and run:
```powershell
node --version
npm --version
```
Both should show version numbers.

### Step 3: Install Dependencies
In PowerShell, navigate to this folder and run:
```powershell
cd "C:\Users\Bharadwaj_varma\Downloads\priject1"
npm install
```

### Step 4: Start Development Server
```powershell
npm run dev
```

### Step 5: Open in Browser
The terminal will show something like:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Open `http://localhost:5173/` in your browser!

---

## Troubleshooting

### If npm/node commands don't work:
- Make sure Node.js is installed
- Restart your terminal/PowerShell
- Check if Node.js is in your PATH environment variable

### If port is already in use:
- Try a different port: `npm run dev -- --port 3000`
- Or kill the process using port 5173

### If you see "Cannot find module" errors:
- Delete `node_modules` folder
- Delete `package-lock.json`
- Run `npm install` again

---

## Quick Commands Summary

**For Standalone HTML:**
```powershell
python -m http.server 8000
# Then visit: http://localhost:8000/standalone.html
```

**For React App:**
```powershell
npm install
npm run dev
# Then visit: http://localhost:5173/
```
