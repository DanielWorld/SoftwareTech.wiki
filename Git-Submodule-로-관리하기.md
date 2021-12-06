https://blog.rixa.kr/52


git submodule 로 관리하기


추가)
### How to download submodule libraries

In Command Line Tools
```
$ git submodule update
```

### How to update the latest submodule commit

In Command Line Tools
```
$ git submodule update --recursive --remote
```

### How to remove submodule
: https://gist.github.com/myusuf3/7f645819ded92bda6677
```
To remove a submodule you need to:

Delete the relevant section from the .gitmodules file.
Stage the .gitmodules changes git add .gitmodules
Delete the relevant section from .git/config.
Run git rm --cached path_to_submodule (no trailing slash).
Run rm -rf .git/modules/path_to_submodule (no trailing slash).
Commit git commit -m "Removed submodule "
Delete the now untracked submodule files rm -rf path_to_submodule
```