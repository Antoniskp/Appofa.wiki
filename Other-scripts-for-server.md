

pm2 flush</br>


pm2 logs newsapp-backend    # Backend logs <br>
pm2 logs newsapp-frontend   # Frontend logs <br>
pm2 logs                      # All logs

Now for manual log management:<br>

Check log sizes:<br>
du -sh ~/.pm2/logs/<br>
ls -lh ~/.pm2/logs/<br>

View logs:<br>
pm2 logs                          # All logs<br>
pm2 logs newsapp-backend --lines 50<br>
pm2 logs newsapp-frontend --lines 50<br>

Clear logs manually:<br>
pm2 flush                         # Clear all logs<br>
pm2 flush newsapp-backend         # Clear only backend logs<br>

Monitor resources in real-time:<br>
pm2 monit<br>

Now you have full control over when and how to clean logs!<br>