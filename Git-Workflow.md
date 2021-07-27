Using Git properly is a big part of contributing to open source projects. This guide is designed to help detail what the average Panix Git workflow looks like so that you can contribute better code, faster.

# Preparation

Before beginning work on a new feature, bug fix, or any other code that will be merged, it is important to prepare the Git environment. The following steps detail how to keep features on individual branches so that pull requests are focused on one feature at a time.

1. The `dev` branch always serve as the base for new branches. Checkout `dev` (`git checkout dev`) before continuing.
2. Ensure that `dev` is up to date by pulling all of the new changes (`git pull`).
3. Once `dev` has been updated, it's now time to create a new branch. (`git checkout -b your-branch-name`)
    * If the feature / bug fix has an associated issue number, prefix the branch name with the issue number.

Once the new branch has been created, all code associated with the feature or bug fix should be committed to this branch. Ideally, branches are limited in scope and accomplish one task at a time. This is not always possible as some issues bleed together, but it remains a good guideline to follow.