# Landkeeper Frontend — PM2 Deployment Guide

This document contains the required commands for deploying and updating the Landkeeper frontend on the server.

## 1. First-Time Setup

Run these commands only for the initial setup:

```bash
cd /var/www/landkeeper-frontend
npm install
npm run build

npm install -g pm2

pm2 start npm --name landkeeper-frontend -- start
pm2 status
pm2 startup
```

### After `pm2 startup`

`pm2 startup` will print a command similar to:

```bash
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u <username> --hp /home/<username>
```

Copy and run the **exact command shown by your server**.

Then run:

```bash
pm2 save
```

> `pm2 startup` is normally needed only during the initial PM2 setup. Do not run it on every deployment.

---

## 2. Check / Restart

Check the application status:

```bash
pm2 status
```

Restart the application:

```bash
pm2 restart landkeeper-frontend
```

---

## 3. New Code Update

Use these commands whenever new code is pushed to the `main` branch:

```bash
cd /var/www/landkeeper-frontend
git pull origin main
npm install
npm run build
pm2 restart landkeeper-frontend
pm2 status
```

### Deployment flow

1. Pull the latest code.
2. Install/update dependencies.
3. Create a new production build.
4. Restart the PM2 process.
5. Check PM2 status.

---

## 4. Check Errors / Logs

Show live logs:

```bash
pm2 logs landkeeper-frontend
```

Show the last 100 log lines:

```bash
pm2 logs landkeeper-frontend --lines 100
```

Useful additional commands:

```bash
pm2 show landkeeper-frontend
pm2 monit
```

---

## 5. Main Deployment Commands

For normal code deployment, these are the main commands:

```bash
cd /var/www/landkeeper-frontend
git pull origin main
npm install
npm run build
pm2 restart landkeeper-frontend
pm2 status
```

If the deployment fails, check:

```bash
pm2 logs landkeeper-frontend --lines 100
```

Then fix the reported issue and run the deployment commands again.

---

## 6. Important Notes

- Make sure the server is on the correct branch before running `git pull origin main`.
- Make sure the required `.env` / environment variables are already configured on the server.
- `npm run build` must complete successfully before restarting the application.
- Do not use `pm2 startup` on every deployment.
- After the first-time setup, `pm2 save` preserves the PM2 process list for server reboots.
