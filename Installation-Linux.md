# Clone the repo
```
git clone https://github.com/vanila-io/wireflow.git
cd wireflow
```

## Dependencies

## Install node-canvas dependencies:
```
sudo apt-get install build-essential g++ libcairo2-dev libjpeg-dev libgif-dev libjpeg8-dev libpango1.0-dev 
```

## Install Basic Dependencies
Install [Meteor](https://www.meteor.com/) and then install yarn and node-gyp for future usage.

```
curl https://install.meteor.com/ | sh
```

```
meteor npm install -g yarn node-gyp
```

## Install other dependencies
```
meteor yarn --ignore-optional
```

## Start the app
```
meteor yarn start
```

In case you want to start the app manually, make sure to include settings, port and database properly.

Assuming you want to run meteor on port 3050, with mongo running up on localhost:27018, and [a settings file](https://github.com/vanila-io/wireflow/blob/master/settings.json), your code will look like following,

```
MONGO_URL=mongodb://localhost:27018 meteor --port 3050 --settings settings.json
```
