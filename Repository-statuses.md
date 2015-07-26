## Unknown
Nothing to describe.

## New
Default status of a repository.

## Promising
Can be applied only to a new repositories.

## Deleted
During the update process of a repository the 404 or similar status was returned from GitHub API. This procedure should be repeated more than once before the physical removal.

## Hopeless
### An assumption
Each promoted repository is popular at the beginning by default. Also it is possible to have a number of repositories which are in trend right now. It doesn't mean that those repositories are useful. We can distinct such a repos by analysing the number of stargazers. If this difference is valuable, we can assume that the repo is dead.

### Process
1. For an old repository, download the list with stars for one months (28 days).
2. Split the stars report by segments (7 segments: 28/4)
3. Calculate the [[variance|https://en.wikipedia.org/wiki/Variance]] for each segment
  - In case of high value (>= 1000), this repository has an anomaly, replace it with a value (1)
  - Save the whole segment otherwise
4. Calculate mean value of segments
5. If the value is small, apply `hopeless`. Otherwise `promising`

### Example

#### Promising
- ansible/ansible
- jkbrzt/httpie
- airbnb/javascript

#### Hopeless
- kafan15536900/ADfree-Player-Offline
- douglascrockford/RQ
- etc.

### Blockers
Sometimes, a repo has a big number of clones. Unfortunately we are not able to gather this number. Though, those repositories are useful but not promising any more. 