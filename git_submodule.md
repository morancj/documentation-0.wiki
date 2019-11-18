# git submodule

`git submodule` can be tricky until you get used to it. Here are some usage tips.

## General usage

If the submodule folder is exposed by your editor, don't edit files in the folder directly: commit from the directory in which you have cloned the `documentation-0.wiki` directory, then create a new commit the the parent repository (e.g. `code-0`) pointing to the specific (usually latest, or `HEAD`) revision of the `documentation-0` repository.

## Using VS Code

Clone the `code-0`, `code-1`, and `documentation-0` repositories wherever you like, but if they share a parent directory, _don't_ open that directory as a new `Workspace` in VS Code.
Instead, add each folder individually to the workspace. This will help prevent editing files in the `wiki` submodule as if they were normal files.
