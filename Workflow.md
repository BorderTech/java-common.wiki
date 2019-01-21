## GitHub Flow
`Bordertech` recommend following the [GitHub Flow](https://help.github.com/articles/github-flow/) workflow. GitHub developed this workflow to make it easy to collaborate on projects regardless of their size or technical expertise.

## Summary of workflow
1. Create a feature branch from the repository.
1. Create, edit, rename, move, or delete files in the new branch.
1. Send a [pull request](https://help.github.com/articles/about-pull-requests/) from your branch with your proposed changes to kick off a discussion.
1. Make changes on your branch as needed. Your [pull request](https://help.github.com/articles/about-pull-requests/) will update automatically.
1. Merge the [pull request](https://help.github.com/articles/about-pull-requests/) once the branch is ready to be merged.
1. Tidy up your branches using the delete button in the pull request or on the branches page.

## Tips
- Anything in the `master` branch is deployable.
- Mandate [pull requests](https://help.github.com/articles/about-pull-requests/) when merging feature branches.
- Mandate [code reviews](https://help.github.com/articles/about-required-reviews-for-pull-requests/) when merging into `master`.
- Always create a new branch to perform a release. Refer [here](https://github.com/BorderTech/java-common/wiki/Releasing) for information specific to releases.
- Delete feature and release branches once merged.

## Variations
For a large piece of development work with a number of team members, it is recommended to:-
1. Create a development branch off `master`.
1. Team members create feature branches off the development branch.
1. Team members do [pull requests](https://help.github.com/articles/about-pull-requests/) to merge features into the development branch.
1. When ready to release, create a release branch off the development branch. Once released perform a [pull request](https://help.github.com/articles/about-pull-requests/) into `master`.
1. Delete the development and release branches.

Note:- This is a simplified version of [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/).

## References
- https://help.github.com/articles/github-flow/
- https://githubflow.github.io/
- https://guides.github.com/introduction/flow/
