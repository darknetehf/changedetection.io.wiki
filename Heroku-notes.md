Some things to consider

- Heroku will destroy your datastore on upgrade, so you must download (click [BACKUP]) and re-upload the `url-list.txt` from the ZIP file on upgrade, but you will lose the 'history' of snapshots
- Heroku will pause your instance if you dont use it (you would miss changes then)