We have set up continuous deployment on Google App Engine as described below :

We used the Google cloud build github application to link our repo with Google cloud build.
Google cloud build deployed the application to app engine using instructions in cloudbuild-noloop.yaml file.
Whenever a push into git repo is made, it triggers a build in Google cloud engine and deploys the system accordingly.