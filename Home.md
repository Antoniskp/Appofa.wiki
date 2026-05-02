Welcome to the Appofa wiki!

#### Complete Clean Update Script

For copy-paste convenience:
```bash
cd /var/www/Appofa && ./scripts/deploy.sh
```

```bash
# Navigate to application directory
cd /var/www/Appofa

# Stop running services
pm2 stop newsapp-backend newsapp-frontend

# Fetch and pull latest changes
git fetch --all
git checkout main
git pull origin main

# Run migrations
npm run migrate

# Remove build artifacts
rm -rf .next

# Clean install dependencies
npm ci

# Build frontend
npm run frontend:build

# Restart services
pm2 restart newsapp-backend newsapp-frontend
pm2 save

# Reload nginx (only if config changed)
# sudo nginx -t && sudo systemctl reload nginx
```

For error logs
```bash

pm2 list
pm2 logs --lines 200

# or
pm2 logs appofa --lines 200

# If you don’t know the process name:

pm2 status

# to clear all PM2 logs, run:
pm2 flush
# That deletes/empties logs for all PM2 apps.

# If you also want to remove old rotated log files from disk, run:

rm -f ~/.pm2/logs/*

# Recommended order:

pm2 flush
rm -f ~/.pm2/logs/*

```

Server match github main
```bash

git fetch origin
git reset --hard origin/main


```

