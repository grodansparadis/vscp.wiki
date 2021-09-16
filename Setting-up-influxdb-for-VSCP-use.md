# Setting up influxdb for VSCP use

This is a simple step by step guide on how to setup [influxdb](https://www.influxdata.com/) for use with a VSCP system. It concentrate on the >2 version only. There is plenty of information available about the earlier versions.

The instructions is for a Debian based (or derived) system. Links are provided to relevant parts that can used for other setups.

## Step 1 - Install

Full install instructions are [here](https://docs.influxdata.com/influxdb/v2.0/install/).

influxdb needs curl so install it first. You do this with

```
sudo apt install curl
```

Now get the [latest version](https://portal.influxdata.com/downloads/) of influxdb with

```
wget https://dl.influxdata.com/influxdb/releases/influxdb2-2.0.8-amd64.deb
```

Install with

```
sudo sudo dpkg -i influxdb2-2.0.8-amd64.deb
```

After the install is finished verify that the influxdb server is running with

```
sudo service influxdb status
```

You can read more about controlling (start/stop/restart) the systemd service [here](https://docs.influxdata.com/influxdb/v2.0/install/?t=Linux#install-influxdb-as-a-service-with-systemd)

## Step 2 - Configure the server

When the server is running it exports a web interface at _http://localhost:8086_. Setup your admin server account in this interface the first thing you do. Note your __token__ and your __organisation__.

Now issue

```
influx config create --active -n config-name -u http://localhost:8086 -t mySuP3rS3cr3tT0keN -o example-org
```

where _mySuP3rS3cr3tT0keN_ is your token and _example-org_ is your organisation.

Note that the web interface is open at this moment. We recommend that you get a [letsencrypt certificate](https://letsencrypt.org/docs/) for your server and follow the steps described [here](https://grodansparadis.com/wordpress/?p=5342) to secure your server. This is entirely optional of course.

## Step 3 - Set environment variable

```
export INFLUX_TOKEN=mySuP3rS3cr3tT0keN
```

where _mySuP3rS3cr3tT0keN_ is your personal token from above. Doing this lets you omit the token when you issue commands.

## Step 4 - Create a bucket

Create  a bucket _vscptest_ we can use for some testing. You will delete it later on in this guide.

## Step 5 - Add some VSCP data

Full info about adding data to influx is [here]()

Before we can do anything useful we need to add some VSCP data to the bucket we created above.

## Step 6 - Query data

Full influx query info is [here](https://docs.influxdata.com/influxdb/v2.0/query-data/execute-queries/influx-query/)


to be continure ....



