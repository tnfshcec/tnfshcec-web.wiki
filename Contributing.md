## Feature requests / Report bugs

Create an issue, describing what the feature / bug is. The more specific the better is the issue description.

## General Pull Request guide

1. [Fork](https://github.com/tnfshcec/tnfshcec-web/fork) the project, or open new branch.
    
    Branch naming conventions:
    
    | Prefix  | Description               |
    |---------|---------------------------|
    | feat/*  | for adding a **feature**. |
    | fix/*   | for fixing a bug.         |
    | chore/* | for adding / making a change that does not affect the features. |

2. Address one (or more) of the [issues](https://github.com/tnfshcec/tnfshcec-web/issues), or do the changes you want.
    - It is advised to work on one feature (fix) at a time.
3. Submit a **Draft PR** to branch `main` once you got something committed (as early as possible?)
4. In the PR message, do state what changes you've made, and what you're trying to complete in the PR.
5. Mark the PR as ready after your goals are done.
    - A PR must pass the build *and* be approved before it gets merged.
    - **Note:** Before merging, formatting the code with Prettier is a great idea: `npm run format`