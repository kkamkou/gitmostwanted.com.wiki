Every repository has the `worth` column. This column represents the weight of a repository among others.

**Default value:** 3

## Conditions
### Increase
- A repository had the [[promising|Repository-statuses#promising]] status in the previous month.

### Decrease
- A repository had the [[hopeless|Repository-statuses#hopeless]] status in the previous month.
- During the update process of a repository the `404` or similar status was returned from GitHub API.
- The latest `mean` value([[process|Repository-statuses#process]] step) is lower than the previous value within the two months range.