Every repository has the `worth` column. This column represents the weight of a repository among others.

**Default value:** 3

## Conditions
### Increase
- Repository had the [[promising|Repository-statuses#promising]] status in the previous month.

### Decrease
- Repository had the [[hopeless|Repository-statuses#hopeless]] status in the previous month.
- `404` HTTP status code or similar was returned from GitHub API during the update process.
- The latest `mean` value(the [[process|Repository-statuses#process]] step) is lower than the previous value within the two months range.