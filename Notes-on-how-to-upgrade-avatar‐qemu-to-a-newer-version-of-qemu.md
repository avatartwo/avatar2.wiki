This is both intended for a reminder for maintainers as well as users who want a specific version not yet supported.

The idea is to re-apply our commits on top of a stable version of qemu.
For that we use `git rebase`.


First, clone the `avatar-qemu` repos:
```sh
git clone https://github.com/avatartwo/avatar-qemu avatar-qemu/
cd avatar-qemu/
```

Add the "official" qemu, for the example we use the mirror on github:
```sh
git remote add official git@github.com:qemu/qemu.git
git fetch official
```

Create a new branch based on the branch where our commits are present:
```sh
git checkout -B new_version current_version
```

Rebase our work on top of the stable qemu version
```sh
git rebase official/stable-X.Y
```

From there, it is often needed to fix conflicts manually.
```sh
git add X Y Z
git rebase --continue
```

Note it is possible to try building qemu after solving conflicts and before continuing rebasing.

Once the rebasing is finished, it may be necessary to modify previous commits to successfully build qemu.
For that:
1. First, identify the commit where the error is to fix.
`git log -p path/to/file` helps to keep track of changes.
2. Then, start an interactive rebasing on the commit hash just before the one identified with `git rebase -i <commit_hash>`.
3. Mark the commit for edit by replacing `pick` by `edit`.
4. Resolve the issue and run:
```sh
git add path/to/file
git commit --amend
```
5. Continue rebasing `git rebase --continue`

Once done, you should have upgraded avatar-qemu, congrats!
