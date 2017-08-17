Some notes on releasing stuff

Main release

```
# Be sure to be on branch develop
# https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

# Stop script at first error
set -e

# Check SNAPSHOT
find . -name 'pom.xml' -exec cat {} \; | grep SNAPSHOT

# Set variables
export KS_VERSION=1.3.2
export KS_SS_VERSION=1.4-SNAPSHOT
export LOCAL_FOLDER=/Users/alessio/Sites/kswebsite
export WEBSITE_ROOT=https://knowledgestore.fbk.eu
export SERVER_FOLDER=/www/hlt-services7
export SERVER_USER_ADDRESS=tomcat@hlt-services7.fbk.eu

# Check everything
mvn clean package install -DskipTests -Prelease

# Creating release
git checkout -b release-$KS_VERSION develop

# Change version
mvn versions:set -DnewVersion=$KS_VERSION
git commit -a -m "Release $KS_VERSION"

# Deploy on Maven Central
# see http://central.sonatype.org/pages/apache-maven.html
mvn clean package install -DskipTests
mvn clean deploy -DskipTests -Prelease

# Website
# mvn clean package site:site site:deploy -DskipTests -Preports -Pchangelog -Pattachments -Dsite-path=file://$LOCAL_FOLDER/ -Dsite.root=$WEBSITE_ROOT/
mvn -T 8 clean package site:site site:deploy -DskipTests -Prelease -Dsite-path=file://$LOCAL_FOLDER/ -Dsite.root=$WEBSITE_ROOT/
ssh $SERVER_USER_ADDRESS mkdir $SERVER_FOLDER/html-$KS_VERSION
ssh $SERVER_USER_ADDRESS mkdir $SERVER_FOLDER/static/files/release/$KS_VERSION
rsync -vaz --progress $LOCAL_FOLDER/* $SERVER_USER_ADDRESS:$SERVER_FOLDER/html-$KS_VERSION/
scp ks-distribution/target/ks-distribution-$KS_VERSION-*.tar.gz $SERVER_USER_ADDRESS:$SERVER_FOLDER/static/files/release/$KS_VERSION/
ssh $SERVER_USER_ADDRESS rm $SERVER_FOLDER/html
ssh $SERVER_USER_ADDRESS ln -s $SERVER_FOLDER/html-$KS_VERSION $SERVER_FOLDER/html

# Release source code
git checkout master
git merge release-$KS_VERSION
git push
git checkout develop
git merge release-$KS_VERSION
git push
git branch -d release-$KS_VERSION
git tag -a $KS_VERSION -m "Version $KS_VERSION" master
git push --tags

# Start again with snapshot
mvn versions:set -DnewVersion=$KS_SS_VERSION
git commit -a -m "Ready for snapshot $KS_SS_VERSION"
git push
```

Site only

```
# Be sure to be on branch develop
# https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

# Stop script at first error
set -e

# Set variables
export KS_VERSION=1.3.2
export KS_SS_VERSION=1.4-SNAPSHOT
export LOCAL_FOLDER=/Users/alessio/Sites/kswebsite
export WEBSITE_ROOT=https://knowledgestore.fbk.eu
export SERVER_FOLDER=/www/hlt-services7
export SERVER_USER_ADDRESS=tomcat@hlt-services7.fbk.eu
export COMMIT_MESSAGE=My commit message

# Check everything
mvn clean package install -DskipTests -Pattachments

# Change version
mvn versions:set -DnewVersion=$KS_VERSION

# Website
mvn clean package site:site site:deploy -DskipTests -Preports -Pchangelog -Pattachments -Dsite-path=file://$LOCAL_FOLDER/ -Dsite.root=$WEBSITE_ROOT/
rsync -vaz --progress $LOCAL_FOLDER/* $SERVER_USER_ADDRESS:$SERVER_FOLDER/html-$KS_VERSION/

# Start again with snapshot
mvn versions:set -DnewVersion=$KS_SS_VERSION
git commit -a -m "$COMMIT_MESSAGE"
git push
```