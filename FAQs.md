**_To be expanded_**

# Help! I can't push my commits to the Swan repository!

Log in to GitHub and access your _Settings_ page. Click on _Developer settings_ and then on _Personal access tokens_. Generate a new token with your desired expiration settings and scopes. Copy the personal access token that will appear on screen, and copy it somewhere safe -- as the page says, you will not see it again.

After that, open the Swan repository from GitHub Desktop. Click on _Repository_ > _Repository settings_. Change the primary remote repository to have the following structure: `https://YOUR_USERNAME_HERE:YOUR_PERSONAL_ACCESS_TOKEN/SwanLab/Swan.git`. You should now be able to push your changes.

Note: for linux users the remote repository structure may be the following:

`https://YOUR_USERNAME_HERE:YOUR_PERSONAL_ACCESS_TOKEN@github.com/SwanLab/Swan.git`

# Which toolboxes are required?
- Signal Processing
- Optimization
- Symbolic
- Curve Fitting
- PDEs
- Machine & Deep Learning
- Image Processing
- Statistics and Machine Learning