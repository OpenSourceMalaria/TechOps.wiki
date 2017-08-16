Let's say that there's a file on Github somewhere, and you'd like to edit it and post a new version. For example a Chemdraw file where you'd like to change the structure of a molecule.

With a Github account you should be able to download the file from the relevant repository ("repo"), modify it and upload a new version (renamed file). If you can't, you need to be given extra permissions.

But doing this directly means you miss out on a powerful aspect of Github, which is able to keep all previous versions of a file without the need to change the filename, and includes a "checking" step before your version of the file is accepted. This helps quality control. This is a guide on how to get involved in editing OSM files on Github.

Step 1. Download and install the Github desktop client.

Step 2. Get the repo onto your computer. Find the repository containing the file that you're interested in. Let's say we've spotted a mistake in a diagram in the wiki for Series 4. So we go to the Series 4 repo, containing all the wiki files, and we need to get all these files onto our laptop. So we download the repo by clicking on the relevant button:

<img src="https://github.com/OpenSourceMalaria/Series4/blob/master/Wiki%20Files/DCNYS/Chase%20Difluorobenzamide.png" alt="The Chase Difluorobenzamide" height="220">

The software puts all the repo files onto your hrad drive where you specify. This version is the Master version of the repo. Now what you can do is open and modify the file you want, save it, and then replace the online file with your new version directly: you just "Commit to Master" and then "sync". Hey presto the online file is updated.

The disadvantage with this is that nobody is alerted to the change and nobody checks it. So you should only do this if you're the only one working on a file and you're absolutely certain that the change is fine. Much better is to use Pull Requests.

Step 3. Create a Pull Request

To work collaboratively you should first create your own branch of the repo. You can do this in hte Desktop client or the website.

Now you can modify the file, and save it. When you're done, commit the file not to the Master branch, but to your own. When this is done, you can "sync" your branch so that the local changes are synced to the website. You can then create a pull request by comparing your branch to the Master. This triggers alerts to people to approve the change.