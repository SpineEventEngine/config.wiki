This repository contains configuration scripts that are shared between sub-projects of the Spine framework.
It should be added to a new repository as a Git submodule:

```bash
git submodule add https://github.com/SpineEventEngine/config
```
Then the latest configuration should be obtained via the following command:
```bash
./config/pull
```

### Procedures for creating a new repository
[Splitting a subfolder out into a new repository](https://help.github.com/en/articles/splitting-a-subfolder-out-into-a-new-repository)

[Encrypting credential files for Travis](https://github.com/SpineEventEngine/config/wiki/Encrypting-Credential-Files-for-Travis)