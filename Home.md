# Welcome to Symath

#### Table of Contents

- [software-structure](#software-structure)
- [Project Management](#project-management)


# Software Structure

## General Structure

We aim to represent all Mathematical expressions as a tree of nodes. 
Although this tree can function through the use of the "root node" of the tree, we have created `Expression.java` to make it more user friendly.

Within this tree, each sub-tree is an another expression represented as simply as possible.
The interface for implementing one of these nodes can be found in `MathNode.java`.

Although you could create a node that directly implement the MathNode.java interface, it is better to extends from the 2 abstract classes that implement it instead.

- `BaseNode.java`
- `OperationNode.java`

Before implementing your own node, it would be good to look at other nodes as an example.


## Utils

- `MathUtils.java`
    - Basic operations that is useful
- `VMap.java`
    - A map used to store the variable's value.
- `Parser.java`
    - Constructs a tree of node to represent an Expression
- `NodeType.java`
    - A enum of all the different type of nodes and how many arguments they require.

# Project Management

Please be familiar with git. Otherwise refer to [here](https://github.com/WalkervilleElementary/ENPH253WIKI/wiki/Git-Style#common-commands) for a list of common git operations.

*DO NOT EVER PUSH DIRECTLY TO MASTER*

If you wish to fix a bug, add a new feature, refactor code, please do it in the following manner.

- Check if someone else is already doing it
    - If they are, do something else
- Make sure your local repository is up to date.
- Branch from `master` and create a new branch for your change
    - start your branch with either
         - `BUG` for a bug fix
         - `FEA` for a feature
         - `REF` for refactoring
    - Please try to make your change as small as possible, so integration is easy
- Make your change
    - Please write unit tests for whatever things you did so that we know it works
- Create a PR from your branch
    - This allows people to provide comments
    - This also makes sure that the travis ci will check through your code.
- Once people are satisfy with your code, REBASE
    - This is a `git` command to make your commit history look nice.
- Merge your PR




