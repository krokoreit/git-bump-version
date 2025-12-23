# git-bump-version


A script for bumping the version number in a project's git tag.

It can be used as a git plumbing command by placing it in a directory, which is added to PATH. You can then invoke it with 'git bump-version' from anywhere in a repository.

The version tag pattern used is 'v1.2.3' (with the digits representing the major.minor.patch version numbers). Each part can be incremented with
```bash
git bump-version -major
git bump-version -minor
git bump-version -patch
```
whereby -patch is the default, i.e. 'git bump-version' will increment the patch part.

</br>

A version number can also be set manually with
```bash
git bump-version -v v8.8.8
```

</br>

The current git tag is shown with
```bash
git bump-version -show
```

</br>

For further details about the usage:
```bash
git bump-version -h
git bump-version --help
```

</br>

Enjoy

&emsp;krokoreit  
&emsp;&emsp;&emsp;<img src="https://github.com/krokoreit/git-bump-version/blob/main/assets/krokoreit-01.svg?raw=true" width="140"/>

</br>

## License
MIT license  
Copyright &copy; 2025 by krokoreit
