- 'origin' for the GitHub repository
- 'upstream' for the Bioconductor repository

### Pull upstream changes
- git fetch --all
- git checkout devel (make sure you are on the appropriate branch)
- git pull devel
- git merge origin/devel (merge origin with the appropriate local branch)
- git checkout master (make sure you are on the appropriate branch)
- git pull
- git merge origin/master (merge origin with the appropriate local branch)

### Push to GitHub and Bioconductor repositories
- git push origin devel (push updates to GitHub's origin devel branch)
- git push upstream devel (push updates to Bioconductor's upstream devel branch)
