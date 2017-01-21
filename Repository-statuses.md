## Unknown
Some data is here. Repository is waiting for the status to be applied.

## New
No data has been gathered yet. Default status for a new repository.

## Deleted
In case the [[worth|Repository-worth]] value is less than `-5`, the repository should be physically removed from the database. In casae of `-2` the repository gets this status.

## Promising
### An assumption
Each promoted repository is popular at the beginning by default. Also it is possible to have a number of repositories which are in trend right now. It doesn't mean that those repositories are useful. We can distinct such repos by analysing the number of stargazers (refs [#127](https://github.com/kkamkou/gitmostwanted.com/issues/127)). If this difference is valuable, we can assume that the repo is dead.

### Process
1. For a [[mature|Repository-maturity]] repository, gmw downloads the list of stars/forks for one months (28 days).
2. Split the stars report by segments (7 segments: 28/4)
3. Calculates the [[variance|https://en.wikipedia.org/wiki/Variance]] of each segment
  - In case of high value (>= 1000), this repository has an anomaly, the segment value is replaced with a new value (`last known mean value` or `1`).
  - Otherwise save the value.
4. Calculates mean value of segments
5. If it is small (less or equals 1), apply `hopeless`. Otherwise `promising`.
6. Every:
 - Two months; the `status` is changed to `new` (hence, jump to #1).
 - Two days; the `worth` value might be decreased if the current `mean` (#3) value is lower than the previous one (`-56 days`).
7. [refs #127](https://github.com/kkamkou/gitmostwanted.com/issues/127)

```
Blockers:
Sometimes, a repo has a big number of clones.
Unfortunately we are not able to gather this number.
Though, those repositories are useful but not promising any more.
```

## Hopeless
See the promising description.