# git submodule

`git submodule` can be tricky until you get used to it. Here are some usage tips.

## General usage

If the submodule folder is exposed by your editor, don't edit files in the folder directly: commit from the directory in which you have cloned the `documentation-0.wiki` directory, then create a new commit the the parent repository (e.g. `code-0`) pointing to the specific (usually latest, or `HEAD`) revision of the `documentation-0` repository.

## Using VS Code

Clone the `code-0`, `code-1`, and `documentation-0` repositories wherever you like, but if they share a parent directory, _don't_ open that directory as a new `Workspace` in VS Code.
Instead, add each folder individually to the workspace. This will help prevent editing files in the `wiki` submodule as if they were normal files.

## Example

If you've already cloned a repository with `submodules`, you should add the submodules with:

```zsh
git submodule update --init --recursive
```

The size of the checkout directory should increase afterwards. Example:

```zsh
code-0 on  develop
➜ du -hs
83K     .
code-0 on  develop
➜ git submodule update --init --recursive
Submodule 'documentation-0' (https://github.com/morancj/documentation-0.wiki.git) registered for path 'documentation-0'
Cloning into '/home/ciaran/Git/GitHub/morancj/wiki-submodule-test/temp/code-0/documentation-0'...
Submodule path 'documentation-0': checked out '2946f9e2e182708c66ae60b316ed7eb56df7dbd9'
code-0 on  develop
➜ du -hs
123K     .

code-0 on  develop
➜
```
