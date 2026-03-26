# Découverte de GIT 

Prise en main de GIT.
![logo de git](./img/git_logo.png)

## Démonstration 

``` 
Ubuntu 
   19  sudo apt update
   20  sudo apt install git-all
```

> Création d'un repo local
 ```bash 
    1  clear
    2  pwd
    3  mkdir bino
    4  cd bino
    5  mkdir 00_git_idgeo
    6  touch readme.md
    7  ls
    8  nano readme.md
    	- Edition du readme.me
    9  history
``` 

**To list files touched by a commit:**

```
- Latest commit:
  git show --name-only --pretty="" HEAD

- Specific commit:
  git show --name-only --pretty="" <commit-hash>

- For all commits (files each commit changed):
  git log --name-only --pretty=format:"%H %an %ad %s"

- Unique files changed across history:
  git log --pretty=format: --name-only | sort -u
````
Replace <commit-hash> as needed.

# Quick setup — if you’ve done this kind of thing before
- **Choose SSH**
```
echo "# 00_git_local_idgeo" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/bino-cpu/00_git_local_idgeo.git
git push -u origin main
```

**…or push an existing repository from the command line**

```
git remote add origin https://github.com/bino-cpu/00_git_local_idgeo.git
git branch -M main
git push -u origin main
```

Run:
```
1. List remotes (optional):
   git remote -v
2. Remove the remote named origin:
   git remote remove origin
Or:
   git remote rm origin
```

**to delete if you go with https in stead of ssh
If you only want to change its URL instead of removing:
   git remote set-url origin NEW_URL
