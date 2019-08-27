To start the app from cold:

```sh
cd /path/to/app
yarn queue:jobs:schedule
pm2 start "yarn start"
```

To stop the app entirely:
```sh
# Get ID of process
pm2 list
# Use that ID to stop
pm2 stop {id}
cd /path/to/app
yarn queue:jobs:unschedule
```

To update the code:
```sh
# 1. First, stop the app as mentioned above
# 2. Then, update:
cd /path/to/app
git pull
yarn install
yarn migrate
# 3. Then, start the app as mentioned above