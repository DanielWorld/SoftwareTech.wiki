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
: https://gist.github.com/myusuf3/7f645819ded92bda6677#gistcomment-2723078
```
This seems to be a more modern version (copied from https://stackoverflow.com/a/36593218/2066118):

# Remove the submodule entry from .git/config
git submodule deinit -f path/to/submodule

# Remove the submodule directory from the superproject's .git/modules directory
rm -rf .git/modules/path/to/submodule

# Remove the entry in .gitmodules and remove the submodule directory located at path/to/submodule
git rm -f path/to/submodule
```