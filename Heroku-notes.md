Some things to consider

- Heroku will destroy your datastore on upgrade, so you must download (click `[BACKUP]`) and re-upload the `url-list.txt` from the ZIP file on upgrade, but you will lose the 'history' of snapshots NOTE - new issue around backup on heroku open https://github.com/dgtlmoon/changedetection.io/issues/348
- Heroku will pause your instance if you dont use it (you would miss changes then) https://devcenter.heroku.com/articles/free-dyno-hours#dyno-sleeping for this reason, Heroku is probably a poor choice of platform