### GET /d/:apiKey/data/:last?

Get list of data.

- `:apiKy` - your Private API Key (you can get it in on your Profile page)
- `:last` - optional parameter. Unix timestamp. Set it to get data from that date.

Response:
```
[
{"_id":"558acd6e3c6391767bb2ad3b","heap":32792,"date":1435145518000,"dateUnixtime":1435159918555},
{"_id":"558acd643c6391767bb2ad3a","heap":32792,"date":1435145508000,"dateUnixtime":1435159908106},
{"_id":"558acd593c6391767bb2ad39","heap":32800,"date":1435145497000,"dateUnixtime":1435159897745},
{"_id":"558acd023c6391767bb2ad38","heap":32792,"date":1435145410000,"dateUnixtime":1435159810217}
]
```

--------

### GET /d/:apiKey?name=value&name2=value2

Insert new data. You can set one or more `name=value` pairs separated by `&`.

- `:apiKy` - your Private API Key (you can get it in on your Profile page)

Response:
```
OK
```