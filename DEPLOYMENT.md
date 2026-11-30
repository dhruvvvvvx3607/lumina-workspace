# Production Deployment Guide: Railway (Backend) & Firebase (Frontend)

## 1. Why Did User Accounts Vanish After 15 Minutes?

### The Root Cause (Render Free Tier Inactivity Sleep)
- **Render's Free Tier** automatically puts web services to sleep after **15 minutes of inactivity** (no inbound HTTP traffic).
- Render free tier containers use an **ephemeral disk**. When Render shuts down an idle container and wakes it back up upon the next request, the entire container is recreated fresh from the Git commit.
- Any new user accounts registered in `data/database.json` during the 15-minute session were completely erased from disk when Render slept. When users reopened the app, their accounts no longer existed in the wiped file, causing a `401 User does not exist` error.

---

## 2. The Permanent Fix (Never Vanish Again)

1. **Always-On Backend on Railway**:
   - Railway services **do not sleep after 15 minutes of inactivity**. They run 24/7 without idle spin-down.
2. **Persistent Volume Storage**:
   - In Railway, you can mount a persistent volume at `/app/data` (configured via `DATA_DIR` in `db.js`). This writes `database.json` to a persistent SSD that survives all restarts, redeployments, and crashes.
3. **Cloud Database (MongoDB Atlas / Railway MongoDB)**:
   - `db.js` includes built-in MongoDB Atlas cloud persistence. Setting the `MONGODB_URI` environment variable saves all users, accounts, and chats into a cloud database.
4. **Automated Keep-Alive Heartbeat**:
   - Built-in `/api/ping` and automatic background heartbeat self-ping keeps the backend alive and actively monitored.
5. **Ultra-Fast Global Frontend on Firebase Hosting**:
   - The frontend is served statically via Google Firebase Hosting CDN (`https://d-communication.web.app`), providing lightning-fast loading, SSL, and instant access.

---

## 3. Undeploying Old Services

### A. Firebase Hosting
Firebase Hosting has already been undeployed using the CLI:
```powershell
npx firebase hosting:disable --force
```
*(Your site `https://d-communication.web.app` is cleanly taken offline until you re-deploy below).*

### B. Render
1. Go to [dashboard.render.com](https://dashboard.render.com).
2. Select your `prism-workspace` / `lumina-workspace` service.
3. Scroll down in the **Settings** tab:
   - Click **Suspend Service** (to pause) OR click **Delete Web Service** (to completely undeploy).

### C. Railway (Old Deployments)
1. Go to [railway.com/dashboard](https://railway.com/dashboard).
2. Open your project. If you have an existing service you want to clean:
   - Click the service &rarr; **Settings** &rarr; **Delete Service**.

---

## 4. Deploying Backend to Railway

Railway runs your Node.js + Socket.io server 24/7 with WebSocket support.

### Step 1: Push latest code to GitHub
Make sure your GitHub repository (`lumina-workspace`) has the latest commits:
```powershell
git push origin main
```

### Step 2: Deploy on Railway
1. Go to [railway.com/new](https://railway.com/new) and sign in.
2. Click **Deploy from GitHub repo**.
3. Select your repository: `dhruvvvvvx3607/lumina-workspace`.
4. Railway will automatically detect `railway.json` and start the build using Nixpacks/Node.js.

### Step 3: Prevent Account Loss (Crucial: Choose Either Option A or B)

#### Option A: Attach a Persistent Volume in Railway (Recommended &bull; 1-Click)
1. In your Railway service view, click **Data** or **Volumes** (or go to service **Settings** &rarr; **Volumes**).
2. Click **+ New Volume** (or **Add Volume**).
3. Set the Mount Path to:
   ```
   /app/data
   ```
4. Click **Add Volume**.
   *All user accounts, chat logs, and uploaded files in `/app/data/database.json` are now permanently saved on persistent storage and will never vanish.*

#### Option B: Connect Free MongoDB Atlas / Railway MongoDB
1. In your Railway project, click **New** &rarr; **Database** &rarr; **Add MongoDB** (or create a free cluster on [mongodb.com/atlas](https://www.mongodb.com/atlas)).
2. In your Railway web service **Variables** tab, add:
   - **`MONGODB_URI`**: your MongoDB connection string (e.g. `${{MongoDB.MONGO_URL}}` or `mongodb+srv://...`).
3. The app will automatically connect and activate cloud database persistence.

### Step 4: Generate Domain
1. In your Railway service, go to **Settings** &rarr; **Networking** &rarr; **Public Networking**.
2. Click **Generate Domain**.
3. Copy your URL (e.g. `https://prism-chat.up.railway.app` or `https://lumina-workspace-production.up.railway.app`).

---

## 5. Deploying Frontend to Firebase Hosting

Deploy the frontend to Firebase:
```powershell
npx firebase deploy --only hosting
```
Your frontend is now live at:
**`https://d-communication.web.app`**

### Connecting Frontend to Railway:
When visiting `https://d-communication.web.app`:
1. The app connects to your Railway backend.
2. If you generated a custom Railway domain, click **"Server: Railway Cloud ⚙️"** on the login screen or in the Settings dropdown to paste your Railway domain (e.g. `https://your-service.up.railway.app`).
3. Click **Connect**. It tests the health ping and saves it to your browser storage.
