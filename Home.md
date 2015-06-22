# Quick Start

For start wokring you need to send some data. Use follow URL to send data by HTTP GET request.

**URL**

`http://charttty.ml/d/<APIKey>?fieldName=value&field2Name=value2`

Where:

`<APIKey>` is your Private API Key (you can see it in Profile section).

`fieldName` is name of field for identity what data we get (also column name in Data section).

`value` is integer or float number, value of `fieldName` (if you send wrong value - it will be zero).

You can add one or more `fieldName=value` pairs separated by `&`.

# Sending data from device

## Sketch for Arduino (Ethernet)

http://www.arduino.cc/en/Tutorial/WebClient

## Sketch for ESP8266 (WiFi)

```cpp
/*
 *  This sketch sends data via HTTP GET requests to data.sparkfun.com service.
 *
 *  You need to get streamId and privateKey at data.sparkfun.com and paste them
 *  below. Or just customize this script to talk to other HTTP servers.
 *
 */

#include <ESP8266WiFi.h>

const char* ssid     = "<Wi-Fi SSID>";
const char* password = "<Wi-Fi Password>";

const char* host = "charttty.ml";
const char* apiKey = "<Private API Key>";

void setup() {
  Serial.begin(115200);
  delay(10);

  // We start by connecting to a WiFi network

  Serial.println();
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);
  
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected");  
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

int value = 0;

void loop() {
  delay(5000);
  ++value;

  Serial.print("connecting to ");
  Serial.println(host);
  
  // Use WiFiClient class to create TCP connections
  WiFiClient client;
  const int httpPort = 80;
  if (!client.connect(host, httpPort)) {
    Serial.println("connection failed");
    return;
  }
  
  // We now create a URI for the request
  String url = "/d/";
  url += apiKey;
  url += "&value=";
  url += value;
  
  Serial.print("Requesting URL: ");
  Serial.println(url);
  
  // This will send the request to the server
  client.print(String("GET ") + url + " HTTP/1.1\r\n" +
               "Host: " + host + "\r\n" + 
               "Connection: close\r\n\r\n");
  delay(10);
  
  // Read all the lines of the reply from server and print them to Serial
  while(client.available()){
    String line = client.readStringUntil('\r');
    Serial.print(line);
  }
  
  Serial.println();
  Serial.println("closing connection");
}
```