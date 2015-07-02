# What is it?

Charttty is web-service for presenting your dynamic data into pretty charts. You can send data like temperature, day light, humidity and Charttty can make pretty dynamic chart for it.

Interface have English, Russian, Ukrainian languages.

You can do with Charttty:
- [x] You can log data from your device into Data table
- [x] You can add new data fields by add data field to URL when you log data
- [x] You can create many charts on one page and see live data
- [x] You can use English, Ukrainian and Russian language or can add yours translation
- [x] You can export all collected data into Excel file
- [x] You can setup events for sending notifications by Email or execute different URL address

# Quick Start

For start wokring you need to send some data. Use follow URL to send data by HTTP GET request.

**URL**

`http://charttty.ml/d/<APIKey>?fieldName=value&field2Name=value2`

Where:

`<APIKey>` is your Private API Key (you can see it in Profile section).

`fieldName` is name of field for identity what data we get (also column name in Data section).

`value` is integer or float number, value of `fieldName` (if you send wrong value - it will be zero).

You can add one or more `fieldName=value` pairs separated by `&`.

# Installation (for project developers)

You need installed `npm`, `node`, `mongod`. Then you can checkout this repository and do `npm i` inside project folder. Then you need to copy and rename `config.sample.json` to `config.json` in folders `<project folder>/` and `<project folder>/public/`. Then you need to edit both config files with your settings. Finally you can run application by `node bin/www`. Open `http://localhost:3000` and enjoy.

# Other stuff

- [Sending data from device](https://github.com/jmas/charttty/wiki/Sending-data-from-device)
- [API methods](https://github.com/jmas/charttty/wiki/API-methods)