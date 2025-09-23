# Re-Deploy script (`re-deploy.sh`)
```sh
#!/usr/bin/env bash

set -e

cd /home/github_gitmostwanted/artifacts

PATH_NEW=`ls -t | grep -v current | grep -v previous | head -n 1`
if [[ -z "${PATH_NEW}" ]]; then
  exit 0
fi

rm -rf previous
mv current previous
mv "${PATH_NEW}" current

cd current

export GMW_GITHUB_SHA=$(cat github.sha)

/usr/local/bin/docker-compose -f docker-compose.yml -f docker-compose-persistent.yml up --detach --force-recreate gmw_web gmw_celery

exit 0
```