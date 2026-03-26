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
