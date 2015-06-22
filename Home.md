# What is it?

Charttty is web-service for presenting your dynamic data into pretty charts. You can send data like temperature, day light, humidity and Charttty can make pretty dynamic chart for it.

# Quick Start

For start wokring you need to send some data. Use follow URL to send data by HTTP GET request.

**URL**

`http://charttty.ml/d/<APIKey>?fieldName=value&field2Name=value2`

Where:

`<APIKey>` is your Private API Key (you can see it in Profile section).

`fieldName` is name of field for identity what data we get (also column name in Data section).

`value` is integer or float number, value of `fieldName` (if you send wrong value - it will be zero).

You can add one or more `fieldName=value` pairs separated by `&`.

# Table of contents

[Sending data from device](https://github.com/jmas/charttty/wiki/Sending-data-from-device)
