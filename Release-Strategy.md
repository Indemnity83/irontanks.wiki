Changes should never be directly committed to master. Instead, all changes and proposals should be done as a pull request. Once accepted, the PR will be squashed into a single commit and rebased into master (no merge commits).  

Every commit to master will trigger an automatic build on Travis-ci. If that build succeeds, the built jar will be uploaded to curseforge automatically as a beta. 

If the build is stable; edit the file on Curse and change it to stable. 

