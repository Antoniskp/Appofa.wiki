Welcome to the Appofa wiki!

`Complete Clean Update Script`
`For copy-paste convenience:`

`# Navigate to application directory`
`cd /var/www/Appofa`

`# Stop running services`
`pm2 stop newsapp-backend newsapp-frontend`

`# Fetch and pull latest changes`
`git fetch --all`
`git checkout main`
`git pull origin main`

`# Run migrations`
`npm run migrate`

`# Remove build artifacts`
`rm -rf .next`

`# Clean install dependencies`
`npm ci`

`# Build frontend`
`npm run frontend:build`

`# Restart services`
`pm2 restart newsapp-backend newsapp-frontend`
`pm2 save`

`# Reload nginx (only if config changed)`
`# sudo nginx -t && sudo systemctl reload nginx`
