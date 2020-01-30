# Build instructions for code-N

## Introduction

Welcome to the documentation-0 wiki! This wiki is used for shared documentation across multiple `code-#` repositories.

Build instructions for code-0 and code-1 are identical. Therefore, they are written to a common wiki here, and surfaced (yuk!) in each `code-#` repository via this `documentation-0` repository. If the instructions for `code-0` and `code-1` (or other future `code-#` projects) were to diverge, this repo could be updated, or extra instructions could be added to the respective `code-#` repositories.

## Prerequisites

A valid GitHub account.
HTTP, HTTPS and SSH network access.
Working IPv4 stack with DNS name resolution.

## Instructions

Common instructions would be written here, if there were any!

## Supported repositories

[`code-0`](https://github.com/morancj/code-0), [`code-1`](https://github.com/morancj/code-1) and [`project-0`](https://github.com/morancj/project-0) are supported by this wiki. If you're using this repo as a submodule, please check which branch you are tracking. In the example below, the `code-0` repo has this wiki repo as a submodule, tracking the same branch:

```zsh
code-0 on  develop
➜ cat .gitmodules
[submodule "documentation-0"]
    path = documentation-0
    url = https://github.com/morancj/documentation-0.wiki.git
    branch = .

code-0 on  develop
➜
```

## Warnings

See [git submodules](git_submodule) for more.
