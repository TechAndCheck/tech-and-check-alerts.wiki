Record of the steps I took setting up the app to run on the dev EC2 instance.

### Don't use these instructions for Production. [Use these.](https://github.com/TechAndCheck/tech-and-check-alerts/wiki/Production-Server-Setup)

```bash
# Attach and mount a data directory at `/data`
# Follow these instructions:
# https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html

# Update package index
sudo apt update

# Install nvm [DEV ONLY]
## Reference: https://github.com/nvm-sh/nvm#install--update-script
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash

# Install node [DEV ONLY; FIND DIFFERENT PROD ANSWER]
nvm install node

# Install Yarn
## 1. Add package repository
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
## 2. Install Yarn, excluding Node (since we handle that with nvm)
sudo apt-get update && sudo apt-get install --no-install-recommends yarn

# Install/setup Postgres
## Reference: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04
## 1. Install
sudo apt install postgresql postgresql-contrib
## 2. Create user (I went with `techychecky`)
sudo -u postgres createuser --interactive
sudo -u postgres psql
### postgres=# \password techychecky
## 3. Create database (I went with `techandcheckalerts`)
sudo -u postgres createdb techandcheckalerts
## 4. Grant appropriate privileges
sudo -u postgres psql
### postgres=# GRANT ALL PRIVILEGES ON DATABASE techandcheckalerts TO techychecky;

# Configure Postgres to use `/data` storage
# Follow these instructions:
# https://www.digitalocean.com/community/tutorials/how-to-move-a-postgresql-data-directory-to-a-new-location-on-ubuntu-18-04

# Install/setup Redis
## Reference: https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04
sudo apt install redis-server
## Secure Redis
sudo vim /etc/redis/redis.conf
## ↑ change `supervised no` to `supervised systemd`
sudo systemctl restart redis.service

# Clone the project
git clone git@github.com:TechAndCheck/tech-and-check-alerts.git
cd tech-and-check-alerts/

# Copy and fill up .env.template
cp .env.template .env

# Install dependencies
yarn install

# Migrate
yarn migrate
```