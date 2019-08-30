# To clone this repo

First we need to get the clone the repo. To do this, click on the "Clone or download" button:
![clone or download](https://raw.githubusercontent.com/betteridiot/b575f19/master/assets/clone.png)

Then click the clipboard button:
![clipboard](https://raw.githubusercontent.com/betteridiot/b575f19/master/assets/clone_link.png)
This copies the repo's address to the clipboard, we will need that for the next step.

In the terminal, navigate to the place where you would like to download the repo into and clone it:
```bash
mkdir dcmb
cd dcmb
git clone <PASTE THE REPO ADDRESS HERE> b575
cd b575
```
When this is done, anytime you want to refresh the repo, just do the following:
```bash
# From the home directory
cd dcmb/b575/
git pull
```
That's it!
