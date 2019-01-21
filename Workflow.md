## GitHub Flow
`Bordertech` recommend following the [GitHub Flow](https://help.github.com/articles/github-flow/) workflow. GitHub developed this workflow to make it easy to collaborate on projects regardless of their size or technical expertise.

## Summary of workflow
- Create a feature `branch` from the repository.
- `Create`, `edit`, `rename`, `move`, or `delete` files in the new `branch`.
- Send a `pull request` from your `branch` with your proposed changes to kick off a discussion.
- Make changes on your `branch` as needed. Your `pull request` will update automatically.
- `Merge` the `pull request` once the `branch` is ready to be `merged`.
- Tidy up your `branches` using the `delete` button in the `pull request` or on the branches page.

## Tips
- Anything in the `master` branch is `deployable`.
- Mandate [Pull Requests](https://help.github.com/articles/about-pull-requests/) when merging `feature` branches.
- Mandate [Code Reviews](https://help.github.com/articles/about-required-reviews-for-pull-requests/) when merging into `master`.
- Create a new branch to perform a `release` as this makes it a lot easier to back out. After a successful `release` and deploy, merge the `release` branch into `master`
- Delete `feature` and `release` branches once merged

## Variations
For a large piece of development work with a number of team members, it is recommended to:-
- Create a `development` branch off `master`
- Team members create `feature` branches off the `development` branch
- Team members do `Pull Requests` to `merge` the `feature` back into the `development` branch
- When ready to `release`, create a `release` branch off the `development` branch and then `merge` into `master`
- Delete the `development` branch

Note:- This is similar to the [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) paradigm

## References
- https://help.github.com/articles/github-flow/
- https://githubflow.github.io/
- https://guides.github.com/introduction/flow/
