Controlling an air conditioner with Daikin APP from Homekit via Homebridge – Yamaden

Introduction

This article describes how to control an air conditioner that supports the Daikin Smart App from Homekit.

Previously, it was possible to check directly from http using “http://”IP address”/airco/get_model_info”, but this method may not be available for firmware updates or recent models. Daikin only supports three methods: Daikin Smart App (hereinafter, Daikin APP), Alexa, and Google Home. Therefore, we will make it possible to operate the Daikin APP with Homekit.

This article will check the operation of the 2023 model A series (AN223AAS) air conditioner. Since the humidification function, such as Urusara, is a separate command, you need to check whether it works correctly with your air conditioner using the steps described below.

Overall flow

Use mitmproxy to capture packets from communications operated with the Daikin APP
Use Postman to POST the captured packets and obtain the response
Analyze the contents of the response
Create a program to POST for operations (Python in this case)
Install and configure Homebridge Cmd4
Create a program for Cmd4

Test operation

Prerequisites

The Daikin air conditioner has Wi-FI functionality and is registered in the Daikin APP on your smartphone
Check the MAC address from the details of the air conditioner in the Daikin APP and set the air conditioner to a fixed IP address (set in the Wi-FI router settings or DHCP server)
Homebridge UI is already set up (I run it on a Raspberry Pi)
Python 3 can be run on the server running Homebridge

Use mitmproxy to capture packets from communications operated with the Daikin APP

Install mitmproxy. For Mac, enter the following command.

$ brew install mitmproxy

Once the installation is complete, start mitmproxy with the following command. *9999 is the port number, so enter any number you like.

$ mitmproxy -p 9999

Connect the device running mitmproxy and your smartphone to the same network, check the private IP address of the device running mitmproxy, and set the proxy on your smartphone.

iPhone: "Settings" → "Wi-Fi" → "Connected Wi-Fi name" → HTTP proxy at the bottom "Configure proxy" → "Manual"

Andoroid: "Settings" → "Network and Internet" → "Internet" → "Connected Wi-Fi name" → "Pencil mark" at the top right → "Advanced settings" → "Proxy" → "Manual"

Server (proxy hostname): 192.168.*.*** (Private IP address of the device that started mitmproxy)

Server (proxy hostname): 192.168.*.*** (Private IP address of the device that started mitmproxy)

Port: 9999 (Port number set earlier)

Authentication: Off

Server (proxy hostname): 192.168.*.*** (Private IP address of the device that started mitmproxy)

Port: 9999 (Port number set earlier)

Authentication: Off

To install the mitmproxy certificate, access "http://mitm.it" in the smartphone browser

Select the target OS and install the profile
iPhone: "Settings" → "General" → "About" → "Certificate Trust Settings" at the bottom → "On" mitmproxy

Launch Daikin APP

When you launch the app, you will see that "HTTP POST 192.168.*.*** /diiot/multireq" is displayed. Select it to check the JSON being posted. Enter "w" and save the file as "./test1.txt".

When you operate the app, such as cooling, "HTTPS PUT api.daikinsmartdb.jp /dsiot/multireq" is displayed. Check the JSON being posted in the same way and save it as test2.txt.

It turns out that you can obtain and operate information by performing the above two POST/PUTs.
POST the captured packet with Postman and get the response

You can also analyze the log obtained from mitmproxy, but since you want to actually change the value and POST to check, use Postman to analyze the response JSON here.

Download and launch the app for the target device (Mac in this case) from Postman.
Select POST and enter "http://192.168.*.***/dsiot/multireq" as the URL (where * is the air conditioner's IP address).
Select "Body" below the URL field and select "raw".
Change "Text" two to the right of raw to "JSON" and enter the contents of the JSON posted from test1.txt in the text box. (The following was written in my test1.txt.)

"to":"/dsiot/edge/adr_0100.dgc_status?filter=pv"

{ "requests":[ { "op":2, "to":"/dsiot/edge/adr_0100.dgc_status?filter=pv" } ] }

{
"requests":[
{
"op":2,
"to":"/dsiot/edge/adr_0100.dgc_status?filter=pv"
}
]
}

Once you have entered the information, click "Send" to send it, and the response will be displayed in JSON below. Paste the response into a suitable text editor such as Visual Studio Code, save it, and use it in the analysis described below.
Analyze the response

The air conditioner information was obtained in the previous request, so analyze the response. Since we have not been able to analyze all the information, we will provide only the minimum necessary information below.

e_A002: p_01: Current operating state (00: Stopped, 01: Operating)

{ "pn": "e_A002", "pt": 1, "pch": [ { "pn": "p_01", "pt": 2, "pv": "00" } ] },

{
"pn": "e_A002",
"pt": 1,
"pch": [
{
"pn": "p_01",
"pt": 2,
"pv": "00"
}
]
},

e_A00B: p_01: Current temperature (Hexadecimal)
e_A00B: p_02: Current humidity (Hexadecimal)

{ "pn": "e_A00B", "pt": 1, "pch": [ { "pn": "p_01", "pt": 3, "pv": "19" }, { "pn": "p_02", "pt": 3, "pv": "32" } ] },

{
"pn": "e_A00B",
"pt": 1,
"pch": [
{
"pn": "p_01",
"pt": 3,
"pv": "19"
},
{
"pn": "p_02",
"pt": 3,
"pv": "32"
}
]
},

From the above, the location where the information is written has been identified.

Next, we will analyze the information required to perform the operation. The information PUT in test2.txt is as follows.

"to": "/dsiot/edges/*******/adr_0100.dgc_status",

{ "requests": [ { "op": 3, "to": "/dsiot/edges/*******/adr_0100.dgc_status", "pc": { "pn": "dgc_status", "pch": [ { "pn": "e_1002", "pch": [ { "pn": "e_A002", "pch": [ { "pn": "p_01", "pv": "00" } ] }, { "pn": "e_3003", "pch": [ { "pn": "p_2D", "pv": "02" } ] }, { "pn": "e_3001", "pch": [ { "pn": "p_01", "pv": "0200" }, ~Omitted~ } ] } ] } } ] }

{
"requests": [
{
"op": 3,
"to": "/dsiot/edges/*******/adr_0100.dgc_status",
"pc": {
"pn": "dgc_status",
"pch": [
{
"pn": "e_1002",
"pch": [
{
"pn": "e_A002",
"pch": [
{
"pn": "p_01",
"pv": "00"
}
]
},
{
"pn": "e_3003",
"pch": [
{
"pn": "p_2D",
"pv": "02"
}
]
},
{
"pn": "e_3001",
"pch": [
{
"pn": "p_01",
"pv": "0200"
},
~Omitted~
}
]
}
]
}
}
]
}

The above JSON was put to the air conditioner's IP address using Postman, but an error occurred due to lack of access permissions.

If you do not use the Daikin server and specify a private IP, only POST is accepted, so change the PUT in Postman to POST.

Also, in "to": "/dsiot/edges/number/adr_0100.dgc_status", change "edges/number/" to "edge/"

By writing "to": "/dsiot/edge/adr_0100.dgc_status", you can now operate the air conditioner.

The JSON to be posted that we analyzed and its meaning are listed below. *If there is a function such as humidification, it has not been verified, so please parse it using the above procedure and create the appropriate JSON to POST.

Common

e_A002: p_01: Operation state after operation (00: Stopped, 01: Operating state)

e_3003: p_2D: Control content (00: Start operation, 01: Stopped, 02: Change settings)

e_3001: p_01: Operation mode (0000: Fan, 0100: Heating, 0200: Cooling, 0300: Automatic, 0500: Dehumidification)

OP: Control (2: Reference system, 3: Control system) e_A002: p_01: Operation state after operation (00: Stopped, 01: Operating state) e_3003: p_2D: Control content (00: Start operation, 01: Stopped, 02: Change settings) e_3001: p_01: Operation mode (0000: Fan, 0100: Heat, 0200: Cool, 0300: Auto, 0500: Dehumidification)

OP: Control (2: Reference, 3: Control)
e_A002: p_01: Operation state after operation (00: Stopped, 01: Operating)
e_3003: p_2D: Control content (00: Start operation, 01: Stop, 02: Change settings)
e_3001: p_01 : Operation mode (0000: Fan, 0100: Heating, 0200: Cooling, 0300: Auto, 0500: Dehumidification)

Cooling

p_02: Cooling set temperature (3A(16)->58(10)->58/2->29(deg))

p_03: Heating set temperature (32(16)->50(10)->50/2->25(deg))

p_05: Cooling fan up/down (000000: OFF, 1 00000: Auto, 0F0000: Swing, 140000: Circulation ON (Airflow up/down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (down))

p_06: Air conditioning air direction left/right (000000: OFF, 0F0000: Swing)

p_09: Air conditioning Air volume (0A00: Auto, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)

p_0B: Humidity in cooling mode (if p_0C is 01) (00: OFF, 0A: 50%, 0B: 55%, 0C: 60%)

p_0C: Humidity in cooling mode (00: OFF, 06: Continuous, 01: ON (requires p_0B))

e_3001: p_02: Cooling set temperature (3A(16)->58(10)->58/2->29(deg)) p_03: Heating set temperature (32(16)->50(10)->50/2->25(deg)) p_05: Cooling airflow up/down (000000:OFF, 100000:Auto, 0F0000:Swing, 140000:Circulation ON (airflow up/down OFF), 010000:1st level (up), 020000:2nd level, 030000:3rd level, 040000:4th level, 050000:5th level, 060000:6th level (down)) p_06: Cooling airflow left/right (000000:OFF, 0F0000:Swing) p_09: Air conditioning fan speed (0A00: Auto, 0B00: Quiet, 0300: Fan speed 1, 0400: Fan speed 2, 0500: Fan speed 3, 0600: Fan speed 4, 0700: Fan speed 5) p_0B: Air conditioning humidity (if p_0C is 01) (00: OFF, 0A: 50%, 0B: 55%, 0C: 60%) p_0C: Humidity in cooling (00: OFF, 06: Continuous, 01: ON (requires p_0B))

e_3001:
p_02: Set temperature in cooling (3A (16)->58 (10)->58/2->29 (deg))
p_03: Set temperature in heating (32 (16)->50 (10)->50/2->25 (deg))
p_05: Air conditioner up/down (000000: OFF, 100000: Auto, 0F0000: Swing, 140000: Circulation ON (Air conditioner up/down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level , 040000: 4th row, 050000: 5th row, 060000: 6th row (bottom))
p_06: Left/right airflow direction for air conditioning (000000: OFF, 0F0000: Swing)
p_09: Airflow volume for air conditioning (0A00: Auto, 0B00: Quiet, 0300: Airflow volume 1, 0400: Airflow volume 2, 0500: Airflow volume 3, 0600: Airflow volume 4, 0700: Airflow volume 5)
p_0B: Airflow humidity (if p_0C is 01) (00: OFF, 0A: 50%, 0B: 55%, 0C: 60%)
p_0C: Airflow humidity (00: OFF, 06: Continuous, 01: ON (requires p_0B))

"to": "/dsiot/edge/adr_0100.dgc_status",

{ "requests": [ { "op": 3, "to": "/dsiot/edge/adr_0100.dgc_status", "pc": { "pn": "dgc_status", "pch": [ { "pn": "e_1002", "pch": [ { "pn": "e_A002", "pch": [ { "pn": "p_01", "pv": "00" } ] }, { "pn": "e_3003", "pch": [ { "pn": "p_2D", "pv": "02" } ] }, { "pn": "e_3001", "pch": [ { "pn": "p_01", "pv": "0200" }, { "pn": "p_02", "pv": "3A" }, { "pn": "p_05", "pv": "100000" }, { "pn": "p_06", "pv": "0F0000" }, { "pn": "p_09", "pv": "0A00" }, { "pn": "p_0B", "pv": "0C" }, { "pn": "p_0C", "pv": "01" } ] } ] } ] } } ] }

{
"requests": [
{
"op": 3,
"to": "/dsiot/edge/adr_0100.dgc_status",
"pc": {
"pn": "dgc_status",
"pch": [
{
"pn": "e_1002",
"pch": [
{
"pn": "e_A002",
"pch": [
{
"pn": "p_01",
"pv": "00"
}
]
},
{
"pn": "e_3003",
"pch": [
{
"pn": "p_2D",
"pv": "02"
}
]
},
{
"pn": "e_3001",
"pch": [
{
"pn": "p_01",
"pv": "0200"
},
{
"pn": "p_02",
"pv": "3A"
},
{
"pn": "p_05",
"pv": "100000"
},
{
"pn": "p_06",
"pv": "0F0000"
},
{
"pn": "p_09",
"pv": "0A00"
},
{
"pn": "p_0B",
"pv": "0C"
},
{
"pn": "p_0C",
"pv": "01"
}
]
}
]
}
]
}
}
]
}

Heating
p_03: Heating temperature setting (32(16)->50(10)->50/2->25(deg))
p_07: Heating fan up/down (000000:OFF, 100000:Auto, 0F0000:Swing, 140000:Circulation ON (fan up/down OFF), 010000:1st level (up), 020000:2nd level, 030000: 3rd level, 040000:4th level, 050000:5th level, 060000:6th level (bottom))

p_08: Heating air direction left and right (000000:OFF, 0F0000:Swing)

p_0A: Heating air volume (0A00:Auto, 0B00:Quiet, 0300:Air volume 1, 0400:Air volume 2, 0500:Air volume 3, 0600:Air volume 4, 0700:Air volume 5)

e_3001: p_03: Heating temperature setting (32(16)->50(10)->50/2->25(deg)) p_07: Heating airflow up/down (000000:OFF, 100000:Auto, 0F0000:Swing, 140000:Circulation ON (airflow up/down OFF), 010000:1st level (up), 020000:2nd level, 030000:3rd level, 040000:4th level, 050000:5th level, 060000:6th level (down)) p_08: Heating airflow left/right (000000:OFF, 0F0000:Swing) p_0A: Heating air volume (0A00: Auto, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)

e_3001:
p_03: Heating temperature setting (32 (16) -> 50 (10) -> 50/2 -> 25 (deg))
p_07: Heating air volume up/down (000000: OFF, 100000: Auto, 0F0000: Swing, 140000: Circulation ON (Air volume up/down) Down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (down))
p_08: Heating airflow direction left and right (000000: OFF, 0F0000: Swing)
p_0A: Heating airflow (0A00: Auto, 0B00: Quiet, 0300: Airflow 1, 0400: Airflow 2, 0500: Airflow 3, 0600: Airflow 4, 0700: Airflow 5)

"to": "/dsiot/edge/adr_0100.dgc_status",

{ "requests": [ { "op": 3, "to": "/dsiot/edge/adr_0100.dgc_status", "pc": { "pn": "dgc_status", "pch": [ { "pn": "e_1002", "pch": [ { "pn": "e_A002", "pch": [ { "pn": "p_01", "pv": "00" } ] }, { "pn": "e_3003", "pch": [ { "pn": "p_2D", "pv": "02" } ] }, { "pn": "e_3001", "pch": [ { "pn": "p_01", "pv": "0100" }, { "pn": "p_03", "pv": "32" }, { "pn": "p_07", "pv": "100000" }, { "pn": "p_08", "pv": "0F0000" }, { "pn": "p_0A", "pv": "0A00" } ] } ] } ] } } ] }

{
"requests": [
{
"op": 3,
"to": "/dsiot/edge/adr_0100.dgc_status",
"pc": {
"pn": "dgc_status",
"pch": [
{
"pn": "e_1002",
"pch": [
{
"pn": "e_A002",
"pch": [
{
"pn": "p_01",
"pv": "00"
}
]
},
{
"pn": "e_3003",
"pch": [
{
"pn": "p_2D",
"pv": "02"
}
]
},
{
"pn": "e_3001",
"pch": [
{
"pn": "p_01",
"pv": "0100"
},
{
"pn": "p_03",
"pv": "32"
},
{
"pn": "p_07",
"pv": "100000"
},
{
"pn": "p_08",
"pv": "0F0000"
},
{
"pn": "p_0A",
"pv": "0A00"
}
]
}
]
}
]
}
}
]
}

Automatic

p_1F: Automatic temperature setting (00: +-0, 01: +0.5 to 0A: +5, FF: -0.5 to F6: -5 (deg))

p_20: Automatic wind up/down (000000: OFF, 100000: Automatic, 0F0000: Swing, 140000: Circulation ON (wind up/down OFF), 010000: 1st level (up), 020000: 2nd level, 03 0000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (bottom))

p_21: Automatic left/right airflow direction (000000: OFF, 0F0000: Swing)

p_26: Automatic airflow (0A00: Automatic, 0B00: Quiet, 0300: Airflow 1, 0400: Airflow 2, 0500: Airflow 3, 0600: Airflow 4, 0700: Airflow 5)

e_3001: p_1F: Automatic temperature setting (00: +-0, 01: +0.5 to 0A: +5, FF: -0.5 to F6: -5 (deg)) p_20: Automatic airflow up/down (000000: OFF, 100000: Automatic, 0F0000: Swing, 140000: Circulation ON (airflow up/down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (down)) p_21: Automatic airflow left/right (000000: OFF, 0F0000: Swing) p_26: Automatic airflow (0A00: Automatic, 0B00: Quiet, 0300: Airflow 1, 0400: Airflow 2, 0500: Airflow 3, 0600: Airflow 4, 0700: Airflow 5)

e_3001:
p_1F: Automatic temperature setting (00: +-0, 01: +0.5 to 0A: +5, FF: -0.5 to F6: -5 (deg))
p_20: Automatic airflow up/down (000000: OFF, 100000: Automatic, 0F0000: Swing, 140000: Circulation ON (airflow up/down OFF), 010000: 1st level (up), 020000: 2nd level, 0 30000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (bottom))
p_21: Automatic left/right air direction (000000: OFF, 0F0000: Swing)
p_26: Automatic air volume (0A00: Automatic, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)

"to": "/dsiot/edge/adr_0100.dgc_status",

{ "requests": [ { "op": 3, "to": "/dsiot/edge/adr_0100.dgc_status", "pc": { "pn": "dgc_status", "pch": [ { "pn": "e_1002", "pch": [ { "pn": "e_A002", "pch": [ { "pn": "p_01", "pv": "00" } ] }, { "pn": "e_3003", "pch": [ { "pn": "p_2D", "pv": "02" } ] }, { "pn": "e_3001", "pch": [ { "pn": "p_01", "pv": "0300" }, { "pn": "p_1F", "pv": "00" }, { "pn": "p_20", "pv": "100000" }, { "pn": "p_21", "pv": "0F0000" }, { "pn": "p_26", "pv": "0A00" } ] } ] } ] } } ] }

{
"requests": [
{
"op": 3,
"to": "/dsiot/edge/adr_0100.dgc_status",
"pc": {
"pn": "dgc_status",
"pch": [
{
"pn": "e_1002",
"pch": [
{
"pn": "e_A002",
"pch": [
{
"pn": "p_01",
"pv": "00"
}
]
},
{
"pn": "e_3003",
"pch": [
{
"pn": "p_2D",
"pv": "02"
}
]
},
{
"pn": "e_3001",
"pch": [
{
"pn": "p_01",
"pv": "0300"
},
{
"pn": "p_1F",
"pv": "00"
},
{
"pn": "p_20",
"pv": "100000"
},
{
"pn": "p_21",
"pv": "0F0000"
},
{
"pn": "p_26",
"pv": "0A00"
}
]
}
]
}
]
}
}
]
}

Airflow

p_24: Airflow up/down (000000: OFF, 0F0000: Swing, 140000: Circulation ON (Airflow up/down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (down))

p_25: Airflow left/right (000000: OFF, 0F0000: Swing)

p_28: Airflow volume (0A00: Auto, 0B00: Quiet, 0300: Volume 1, 0400: Volume 2, 0500: Volume 3, 0600: Volume 4, 0700: Volume 5)

e_3001: p_24: Up/Down Airflow (000000:OFF, 0F0000:Swing, 140000:Circulation ON (Up/Down Airflow OFF), 010000:1st level (up), 020000:2nd level, 030000:3rd level, 040000:4th level, 050000:5th level, 060000:6th level (down)) p_25: Left/right airflow direction (000000:OFF, 0F0000:Swing) p_28: Airflow volume (0A00: Auto, 0B00: Quiet, 0300: Airflow 1, 0400: Airflow 2, 0500: Airflow 3, 0600: Airflow 4, 0700: Airflow 5)

e_3001:
p_24: Airflow up/down (000000: OFF, 0F0000: Swing, 140000: Circulation ON (Airflow up/down OFF), 010000: 1st level (top), 020000: 2nd level, 030000:3rd level, 040000:4th level, 050000:5th level, 060000:6th level (bottom))
p_25: Airflow direction (000000:OFF, 0F0000:Swing)
p_28: Airflow volume (0A00:Auto, 0B00:Quiet, 0300:Airflow volume 1, 0400:Airflow volume 2, 0500:Airflow volume 3, 0600:Airflow volume 4, 0700:Airflow volume 5)

"to": "/dsiot/edge/adr_0100.dgc_status",

{ "requests": [ { "op": 3, "to": "/dsiot/edge/adr_0100.dgc_status", "pc": { "pn": "dgc_status", "pch": [ { "pn": "e_1002", "pch": [ { "pn": "e_A002", "pch": [ { "pn": "p_01", "pv": "00" } ] }, { "pn": "e_3003", "pch": [ { "pn": "p_2D", "pv": "02" } ] }, { "pn": "e_3001", "pch": [ { "pn": "p_01", "pv": "0000" }, { "pn": "p_24", "pv": "0F0000" }, { "pn": "p_25", "pv": "0F0000" }, { "pn": "p_28", "pv": "0A00" } ] } ] } ] } } ] }

{
"requests": [
{
"op": 3,
"to": "/dsiot/edge/adr_0100.dgc_status",
"pc": {
"pn": "dgc_status",
"pch": [
{
"pn": "e_1002",
"pch": [
{
"pn": "e_A002",
"pch": [
{
"pn": "p_01",
"pv": "00"
}
]
},
{
"pn": "e_3003",
"pch": [
{
"pn": "p_2D",
"pv": "02"
}
]
},
{
"pn": "e_3001",
"pch": [
{
"pn": "p_01",
"pv": "0000"
},
{
"pn": "p_24",
"pv": "0F0000"
},
{
"pn": "p_25",
"pv": "0F0000"
},
{
"pn": "p_28",
"pv": "0A00"
}
]
}
]
}
}
]
}

Dehumidification

p_22: Dehumidification wind direction up/down (000000: OFF, 100000: Auto, 0F0000: Swing, 140000: Circulation ON (wind direction up/down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (down))

p_23: Automatic wind direction left/right (000000: OFF, 0F00 00: Swing)

p_27: Automatic airflow (0A00: Automatic, 0B00: Quiet, 0300: Airflow 1, 0400: Airflow 2, 0500: Airflow 3, 0600: Airflow 4, 0700: Airflow 5)

p_30: Dehumidification humidity (if p_31 is 01) (00: OFF, 0A: 50%, 0B: 55%, 0C: 60%)

p_31: Dehumidification humidity (00: OFF, 06: Continuous, 01: ON (p_30 required))

e_3001: p_22: Dehumidification airflow up/down (000000:OFF, 100000:Auto, 0F0000:Swing, 140000:Circulation ON (airflow up/down OFF), 010000:1st level (up), 020000:2nd level, 030000:3rd level, 040000:4th level, 050000:5th level, 060000:6th level (down)) p_23:Automatic airflow left/right (000000:OFF, 0F0000:Swing) p_27:Automatic airflow (0A00:Auto, 0B00:Quiet, 0300:Airflow 1, 0400:Airflow 2, 0500:Airflow 3, 0600:Airflow 4, 0700:Airflow 5) p_30: Dehumidification humidity (if p_31 is 01) (00: OFF, 0A: 50%, 0B: 55%, 0C: 60%) p_31: Dehumidification humidity (00: OFF, 06: Continuous, 01: ON (p_30 required))

e_3001:
p_22: Dehumidification airflow up/down (000000: OFF, 100000: Automatic, 0F0000: Swing, 140000: Circulation ON (airflow up/down OFF), 010000: 1st level (up), 020000: 2nd level, 030000: 3rd level, 040000: 4th level, 050000: 5th level, 060000: 6th level (down))
p_23: Automatic Dynamic left/right air direction (000000: OFF, 0F0000: Swing)
p_27: Automatic air volume (0A00: Automatic, 0B00: Quiet, 0300: Air volume 1, 0400: Air volume 2, 0500: Air volume 3, 0600: Air volume 4, 0700: Air volume 5)
p_30: Dehumidification humidity (if p_31 is 01) (00: OFF, 0A: 50%, 0B: 55%, 0C: 60%)
p_31: Dehumidification humidity (00: OFF, 06: Continuous, 01: ON (p_30 required))

"to": "/dsiot/edge/adr_0100.dgc_status",

{ "requests": [ { "op": 3, "to": "/dsiot/edge/adr_0100.dgc_status", "pc": { "pn": "dgc_status", "pch": [ { "pn": "e_1002", "pch": [ { "pn": "e_A002", "pch": [ { "pn": "p_01", "pv": "00" } ] }, { "pn": "e_3003", "pch": [ { "pn": "p_2D", "pv": "02" } ] }, { "pn": "e_3001", "pch": [ { "pn": "p_01", "pv": "0500" }, { "pn": "p_22", "pv": "100000" }, { "pn": "p_23", "pv": "0F0000" }, { "pn": "p_27", "pv": "0A00" }, { "pn": "p_30", "pv": "0A" }, { "pn": "p_31", "pv": "01" } ] } ] } ] } } ] }

{
"requests": [
{
"op": 3,
"to": "/dsiot/edge/adr_0100.dgc_status",
"pc": {
"pn": "dgc_status",
"pch": [
{
"pn": "e_1002",
"pch": [
{
"pn": "e_A002",
"pch": [
{
"pn": "p_01",
"pv": "00"
}
]
},
{
"pn": "e_3003",
"pch": [
{
"pn": "p_2D",
"pv": "02"
}
]
},
{
"pn": "e_3001",
"pch": [
{
"pn": "p_01",
"pv": "0500"
},
{
"pn": "p_22",
"pv": "100000"
},
{
"pn": "p_23",
"pv": "0F0000"
},
{
"pn": "p_27",
"pv": "0A00"
},
{
"pn": "p_30",
"pv": "0A"
},
{
"pn": "p_31",
"pv": "01"
}
]
}
]
}
}
]
}

Create a program that POSTs for operation.
Now that we can actually operate it by posting the above JSON using Postman, we will create a program to do the POST using Python.

url = "http://192.168.*.***/dsiot/multireq"

param = {"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": "00"}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": "02"}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": "0200"},{"pn": "p_02","pv": "3A"},{"pn": "p_05","pv": "100000"},{"pn": "p_06","pv": "0F0000"},{"pn": "p_09","pv": "0A00"},{"pn": "p_0B","pv": "0C"},{"pn": "p_0C","pv": "01"}]}]}]}}]}

r = requests.post(url, param)

import requests import json #Specify the IP address of the air conditioner url = "http://192.168.*.***/dsiot/multireq" #For cooling param = {"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": "00"}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": "02"}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": "0200"},{"pn": "p_02","pv": "3A"},{"pn": "p_05","pv": "100000"},{"pn": "p_06","pv": "0F0000"},{"pn": "p_09","pv": "0A00"},{"pn": "p_0B","pv": "0C"},{"pn": "p_0C","pv": "01"}]}]}]}}]} r = requests.post(url, param)

import requests
import json

#Specify the IP address of the air conditioner
url = "http://192.168.*.***/dsiot/multireq"

#For cooling
param = {"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": "00"}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": "02"}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": "0200"},{"pn": "p_02","pv": "3A"},{"pn": "p_05","pv": "100000"},{"pn": "p_06","pv": "0F0000"},{"pn": "p_09","pv": "0A00"},{"pn": "p_0B","pv": "0C"},{"pn": "p_0C","pv": "01"}]}]}]}}]}

r = requests.post(url, param)

In param, specify the JSON to be controlled that was analyzed earlier.

Run the program and confirm that it operates in cooling mode.

Install and configure Homebridge Cmd4

Add Cmd4 to Homebridge to be able to control the air conditioner from Homekit.

Log in to Homebridge UI and search for "Cmd4" in the plugins.

Install "Homebridge Cmd4".

Add the following to "JSON Config" in "Settings".

"queueType": "Sequential"

"currentHeaterCoolerState": 0,

"targetHeaterCoolerState": 2,

"currentTemperature": 25,

"coolingThresholdTemperature": 27,

"heatingThresholdTemperature": 20,

"temperatureDisplayUnits": "CELSIUS",

"manufacturer": "Daikin",

"stateChangeResponseTime": 1,

"characteristic": "active"

"characteristic": "targetHeaterCoolerState"

"characteristic": "coolingThresholdTemperature"

"characteristic": "heatingThresholdTemperature"

"characteristic": "currentHeaterCoolerState"

"characteristic": "currentTemperature"

"state_cmd": "python3 /home/homebridge/daikin.py"

"type": "HumiditySensor",

"currentRelativeHumidity": 1,

"statusFault": "NO_FAULT",

"statusTampered": "NOT_TAMPERED",

"statusLowBattery": "BATTERY_LEVEL_NORMAL",

"manufacturer": "Daikin",

"stateChangeResponseTime": 3,

"characteristic": "currentRelativeHumidity"

"state_cmd": "python3 /home/homebridge/daikin.py"

{ "platform": "Cmd4", "name": "Cmd4", "timeout": 10000, "interval": 1000, "queueTypes": [ { "queue": "A", "queueType": "Sequential" } ], "accessories": [ { "type": "HeaterCooler", "displayName": "Air Conditioner 1", "name": "Air Conditioner 1", "active": 0, "currentHeaterCoolerState": 0, "targetHeaterCoolerState": 2, "currentTemperature": 25, "rotationSpeed": 100, "coolingThresholdTemperature": 27, "heatingThresholdTemperature": 20, "temperatureDisplayUnits": "CELSIUS", "manufacturer": "Daikin", "model": "AN223AAS-W", "stateChangeResponseTime": 1, "queue": "A", "polling": [ { "characteristic": "active" }, { "characteristic": "targetHeaterCoolerState" }, { "characteristic": "coolingThresholdTemperature" }, { "characteristic": "heatingThresholdTemperature" }, { "characteristic": "currentHeaterCoolerState" }, { "characteristic": "currentTemperature" } ], "state_cmd": "python3 /home/homebridge/daikin.py" }, { "type": "HumiditySensor", "displayName": "AC1", "name": "AC1 Humidity", "currentRelativeHumidity": 1, "statusActive": "TRUE", "statusFault": "NO_FAULT", "statusTampered": "NOT_TAMPERED", "statusLowBattery": "BATTERY_LEVEL_NORMAL", "manufacturer": "Daikin", "model": "AN223AAS-W", "stateChangeResponseTime": 3, "queue": "A", "polling": [ { "characteristic": "currentRelativeHumidity" } ], "state_cmd": "python3 /home/homebridge/daikin.py" } ] }

{
"platform": "Cmd4",
"name": "Cmd4",
"timeout": 10000,
"interval": 1000,
"queueTypes": [
{
"queue": "A",
"queueType": "Sequential"
}
],
"accessories": [
{
"type": "HeaterCooler",
"displayName": "Air Conditioner 1",
"name": "Air Conditioner 1",

"active": 0,

"currentHeaterCoolerState": 0,

"targetHeaterCoolerState": 2,

"currentTemperature": 25,

"rotationSpeed": 100,

"coolingThresholdTemperature": 27,

"heatingThresholdTemperature": 20,

"temperatureDisplayUnits": "CELSIUS",

"manufacturer": "Daikin",

"model": "AN223AAS-W",

"stateChangeResponseTime": 1,

"queue": "A",

"polling": [

{

"characteristic": "active"

},

{

"characteristic": "targetHeaterCoolerState"

},

{

"characteristic": "coolingThresholdTemperature"

},

{

"characteristic": "heatingThresholdTemperature"

},
{
"characteristic": "currentHeaterCoolerState"
},
{
"characteristic": "currentTemperature"
}
],
"state_cmd": "python3 /home/homebridge/daikin.py"
},
{
"type": "HumiditySensor",
"displayName": "Air Conditioner 1",
"name": "Air Conditioner 1 Humidity",
"currentRelativeHumidity": 1,
"statusActive": "TRUE",
"statusFault": "NO_FAULT",
"statusTampered": "NOT_TAMPERED",
"statusLowBattery": "BATTERY_LEVEL_NORMAL",
"manufacturer": "Daikin",
"model": "AN223AAS-W",
"stateChangeResponseTime": 3,
"queue": "A",
"polling": [
{
"characteristic": "currentRelativeHumidity"
}
],
"state_cmd": "python3 /home/homebridge/daikin.py"
}
]
}
Since Cmd4 air conditioners do not have a humidity sensor, a humidity sensor accessory is added separately.
The path to state_cmd should be specified as the path to the storage destination of the Python file created in the next chapter.

Please refer to the Cmd4 reference for details, but the items specified in characteristic are polled in order.

Commands for polling

$ python3 daikin.py Get Air Conditioner 1 currentTemperature

$ python3 daikin.py Get Air Conditioner 1 currentTemperature

$ python3 daikin.py Get Air Conditioner 1 currentTemperature

Commands for operating Air Conditioners

$ python3 daikin.py Set Air Conditioner 1 Active 1

$ python3 daikin.py Set Air Conditioner 1 Active 1

$ python3 daikin.py Set Air Conditioner 1 Active 1

First argument: Get for polling, Set for operation
Second argument: displayName (if there are two air conditioners, add Air Conditioner 2 to the JSON Config in Cmd4)
Third argument: characteristic (currentTemperature is the current temperature, Active is the operating state)
Fourth argument: Specify the operation content when Set with a number. The numerical values ​​for each characteristic are listed below.
*For Get, the current status is returned (for currentTemperature, the temperature is returned).

Active: Air conditioner operation status (0: off, 1: on)

TargetHeaterCoolerState: Operation status (0: auto, 1: cooling, 2: heating)

CoolingThresholdTemperature: Cooling temperature setting (specify temperature in decimal)

HeatingThresholdTemperature: Heating temperature setting (specify temperature in decimal)

CurrentHeaterCoolerState: Current operation status (0: stopped, 1: idle, 2: heating, 3: cooling)

CurrentTemperature: Current temperature (specify temperature in decimal)

CurrentRelativeHumidity: Current humidity (specify humidity in decimal)

Active: Air conditioner operation status (0: off, 1: on) TargetHeaterCoolerState: Operation status (0: auto, 1: cooling, 2: heating) CoolingThresholdTemperature: Cooling temperature setting (specify temperature in decimal) HeatingThresholdTemperature: Heating temperature setting (specify temperature in decimal) CurrentHeaterCoolerState: Current operating state (0: Stopped, 1: Idle, 2: Heating, 3: Cooling) CurrentTemperature: Current temperature (specify temperature in decimal) CurrentRelativeHumidity: Current humidity (specify humidity in decimal)

Active: Air conditioner operation status (0: off, 1: on)

TargetHeaterCoolerState: Operation state (0: automatic, 1: cooling, 2: heating)

CoolingThresholdTemperature: Cooling temperature setting (specify temperature in decimal)

HeatingThresholdTemperature: Heating temperature setting (specify temperature in decimal)

CurrentHeaterCoolerState: Current operation state (0: stopped, 1: idle, 2: heating, 3: cooling)

CurrentTemperature: Current temperature (specify temperature in decimal)

CurrentRelativeHumidity: Current humidity (specify humidity in decimal)

Create a program for Cmd4

Create a Python program to be called from Cmd4.

url = "http://192.168.*.***/dsiot/multireq"

url = "http://192.168.*.***/dsiot/multireq"

param_stat = '{"requests":[{"op":2, "to":"/dsiot/edge/adr_0100.dgc_status?filter=pv"}]}'

r = requests.post(url, param_stat)

temp = int(json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][5]["pch"][0]["pv"]).strip('"'), 16) #Temperature

hum = int(json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][5]["pch"][1]["pv"]).strip('"'), 16) #Humidity

e_A002 = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][3]["pch"][0]["pv"])

p = {} #Register "p_**" of e_3001 in the dictionary to make it easier to change the value

key = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][14]["pch"][i]["pn"]).strip('"')

val = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][14]["pch"][i]["pv"])

if args[3] == "CurrentHeaterCoolerState":

if e_A002[2] == "0": #When stopped

elif p["p_01"] == '"0100"': #Operating in heating mode

elif p["p_01"] == '"0200"': #Operating in cooling mode

elif args[3] == "CurrentTemperature": #Current temperature

elif args[3] == "Active": #Current operating status

elif args[3] == "TargetHeaterCoolerState":

if p["p_01"] == '"0300"': #Automatic

elif p["p_01"] == '"0100"': #Heating

elif p["p_01"] == '"0200"': #Cooling

elif args[3] == "CoolingThresholdTemperature":

if p["p_01"] == '"0300"': #Automatic

temp_a = int(p["p_1F"].strip('"'),16) #Convert the specified temperature to a decimal

if temp_a < 0x80: #If +Temp is set

print(temp + temp_a * 0.5)

print(temp + (temp_a - 0x100) * 0.5)

else: #Convert the hexadecimal temperature to a decimal if not automatic

print(int(p["p_02"].strip('"'), 16)/2)

elif args[3] == "HeatingThresholdTemperature":

if p["p_01"] == '"0300"':

temp_a = int(p["p_1F"].strip('"'),16)

print(temp + temp_a * 0.5)

print(temp + (temp_a - 0x100) * 0.5)

print(int(p["p_03"].strip('"'), 16)/2)

elif args[3] == "CurrentRelativeHumidity":

if e_A002 == '"00"': #Currently stopped

if e_A002 == '"01"': #Currently running

elif args[3] == "TargetHeaterCoolerState":

elif args[3] == "CoolingThresholdTemperature":

if p["p_01"] == '"0300"': #If automatic, convert the specified temperature to +- temperature (hexadecimal).

p["p_1F"] = "{:03x}".format(0x100 + int((float(args[4]) - temp)*2))

p["p_1F"] = '"' + p["p_1F"][-2:] + '"'

else: #If not automatic, convert the specified temperature to hexadecimal.

p["p_02"] = '"'+'{:02x}'.format(int(float(args[4])*2))+'"'

elif args[3] == "HeatingThresholdTemperature":

if p["p_01"] == '"0300"': #If automatic, convert the specified temperature to +- temperature (hexadecimal).

p["p_1F"] = "{:03x}".format(0xff +1 + int((float(args[4]) - temp)*2))

p["p_1F"] = '"' + p["p_1F"][-2:] + '"'

else: #If not automatic, convert the specified temperature to hexadecimal.

p["p_03"] = '"'+'{:02x}'.format(int(float(args[4])*2))+'"'

else: #Abnormal termination if the specified characteristic does not exist

if p["p_01"] == '"0000"': #Blow air

param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_24","pv": '+p["p_24"]+'},{"pn": "p_25","pv": '+p["p_25"]+'},{"pn": "p_28","pv": '+p["p_28"]+'}]}]}]}}]}'

elif p["p_01"] == '"0100"': #heating

param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_03","pv": '+p["p_03"]+'},{"pn": "p_07","pv": '+p["p_07"]+'},{"pn": "p_08","pv": '+p["p_08"]+'},{"pn": "p_0A","pv": '+p["p_0A"]+'}]}]}]}]}'

elif p["p_01"] == '"0200"': #cooling

param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_02","pv": '+p["p_02"]+'},{"pn": "p_05","pv": '+p["p_05"]+'},{"pn": "p_06","pv": '+p["p_06"]+'},{"pn": "p_09","pv": '+p["p_09"]+'},{"pn": "p_0B","pv": '+p["p_0B"]+'},{"pn": "p_0C","pv": '+p["p_0C"]+'}]}]}]}]}'

elif p["p_01"] == '"0300"': #Automatic

param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_1F","pv": '+p["p_1F"]+'},{"pn": "p_20","pv": '+p["p_20"]+'},{"pn": "p_21","pv": '+p["p_21"]+'},{"pn": "p_26","pv": '+p["p_26"]+'}]}]}]}]}'

elif p["p_01"] == '"0500"': #Dehumidify

param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_22","pv": '+p["p_22"]+'},{"pn": "p_23","pv": '+p["p_23"]+'},{"pn": "p_27","pv": '+p["p_27"]+'},{"pn": "p_30","pv": '+p["p_30"]+'},{"pn": "p_31","pv": '+p["p_31"]+'}]}]}]}]}'

r = requests.post(url, param)

import requests import json import sys args = sys.argv #Determine the target device if args[2] == "Air conditioner 1": url = "http://192.168.*.***/dsiot/multireq" elif args[2] == "Air conditioner 2": url = "http://192.168.*.***/dsiot/multireq" else: exit(1) #Get the status of the air conditioner param_stat = '{"requests":[{"op":2, "to":"/dsiot/edge/adr_0100.dgc_status?filter=pv"}]}' r = requests.post(url, param_stat) data = r.json() #Get air conditioner data temp = int(json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][5]["pch"][0]["pv"]).strip('"'), 16) #Temperature hum = int(json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][5]["pch"][1]["pv"]).strip('"'), 16) #Humidity e_A002 = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][3]["pch"][0]["pv"]) e_3003 = '"02"' #Change settings p = {} #Register "p_**" of e_3001 in the dictionary to make it easier to change the value. for i in range(24): key = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][14]["pch"][i]["pn"]).strip('"') val = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][14]["pch"][i]["pv"]) p[key] = val #Polling (current operation state) if args[1] == "Get": #Air conditioner if args[3] == "CurrentHeaterCoolerState": if e_A002[2] == "0": #When stopped print(0) elif p["p_01"] == '"0100"': #Operating in heating mode print(2) elif p["p_01"] == '"0200"': #Operating in cooling print(3) else: #When not stopped, heating, or cooling print("1") elif args[3] == "CurrentTemperature": #Current temperature print(temp) elif args[3] == "Active": #Current operating status print(e_A002[2]) elif args[3] == "TargetHeaterCoolerState": if p["p_01"] == '"0300"': #Automatic print(0) elif p["p_01"] == '"0100"': #Heating print(1) elif p["p_01"] == '"0200"': #Cooling print(2) elif args[3] == "CoolingThresholdTemperature": if p["p_01"] == '"0300"': #In case of automatic temp_a = int(p["p_1F"].strip('"'),16) #Convert specified temperature to decimal if temp_a < 0x80: #If set as positive temperature print(temp + temp_a * 0.5) else: ##If set as negative temperature print(temp + (temp_a - 0x100) * 0.5) else: #Convert hexadecimal temperature to decimal if not automatic print(int(p["p_02"].strip('"'), 16)/2) elif args[3] == "HeatingThresholdTemperature": if p["p_01"] == '"0300"': temp_a = int(p["p_1F"].strip('"'),16) if temp_a < 0x80: print(temp + temp_a * 0.5) else: print(temp + (temp_a - 0x100) * 0.5) else: print(int(p["p_03"].strip('"'), 16)/2) #Humidity elif args[3] == "CurrentRelativeHumidity": print(hum) exit(0) #Control process if args[1] == "Set": #Start/stop process if args[3] == "Active": #Start operation if args[4] == "1": if e_A002 == '"00"': #If currently stopped e_A002 = '"01"' e_3003 = '"00"' else: #Do not process if currently operating exit(0) #Stop process elif args[4] == "0": if e_A002 == '"01"': #If currently operating e_A002 = '"00"' e_3003 = '"01"' else: #Do not process if currently stopped exit(0) #Change operation state elif args[3] == "TargetHeaterCoolerState": if args[4] == "0": #Automatic p["p_01"] = '"0300"' elif args[4] == "1": #Heating p["p_01"] = '"0100"' elif args[4] == "2": #Cooling p["p_01"] = '"0200"' #Change cooling temperature elif args[3] == "CoolingThresholdTemperature": if p["p_01"] == '"0300"': #In the case of automatic, convert the specified temperature to +- temperature (hexadecimal) p["p_1F"] = "{:03x}".format(0x100 + int((float(args[4]) - temp)*2)) p["p_1F"] = '"' + p["p_1F"][-2:] + '"' else: #If not automatic, convert the specified temperature to hexadecimal. p["p_02"] = '"'+'{:02x}'.format(int(float(args[4])*2))+'"' elif args[3] == "HeatingThresholdTemperature": if p["p_01"] == '"0300"': #If it is automatic, convert the specified temperature to +- temperature (hexadecimal). p["p_1F"] = "{:03x}".format(0xff +1 + int((float(args[4]) - temp)*2)) p["p_1F"] = '"' + p["p_1F"][-2:] + '"' else: #If it is not automatic, convert the specified temperature to hexadecimal. p["p_03"] = '"'+'{:02x}'.format(int(float(args[4])*2))+'"' else: #If the specified characteristic does not exist, terminate abnormally exit(1) #Operation mode if p["p_01"] == '"0000"': #Air flow param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_24","pv": '+p["p_24"]+'},{"pn": "p_25","pv": '+p["p_25"]+'},{"pn": "p_28","pv": '+p["p_28"]+'}]}]}]}}]}' elif p["p_01"] == '"0100"': #Heating param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_03","pv": elif p["p_01"] == '"0200"': #cooling param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_02","pv": '+p["p_02"]+'},{"pn": "p_05","pv": '+p["p_05"]+'},{"pn": "p_06","pv": elif p["p_01"] == '"0300"': #Automatic param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_1F","pv": '+p["p_1F"]+'},{"pn": "p_20","pv": '+p["p_20"]+'},{"pn": "p_21","pv": elif p["p_01"] == '"0500"': #Dehumidify param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_22","pv": '+p["p_22"]+'},{"pn": "p_23","pv": '+p["p_23"]+'},{"pn": "p_27","pv": '+p["p_27"]+'},{"pn": "p_30","pv": '+p["p_30"]+'},{"pn": "p_31","pv": '+p["p_31"]+'}]}]}]}}]}' else: exit(1) r = requests.post(url, param) exit(0) exit(1)

import requests
import json
import sys

args = sys.argv

#Determine target device
if args[2] == "Air conditioner 1":
url = "http://192.168.*.***/dsiot/multireq"
elif args[2] == "Air conditioner 2":
url = "http://192.168.*.***/dsiot/multireq"
else:
exit(1)

#Get air conditioner status
param_stat = '{"requests":[{"op":2, "to":"/dsiot/edge/adr_0100.dgc_status?filter=pv"}]}'
r = requests.post(url, param_stat)
data = r.json()

#Get air conditioner data
temp = int(json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][5]["pch"][0]["pv"]).strip('"'), 16) #Temperature
hum = int(json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][5]["pch"][1]["pv"]).strip('"'), 16) #Humidity
e_A002 = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][3]["pch"][0]["pv"])
e_3003 = '"02"' #Change settings
p = {} #Register "p_**" of e_3001 in the dictionary to make it easier to change the value
for i in range(24):
key = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][14]["pch"][i]["pn"]).strip('"')
val = json.dumps(data["responses"][0]["pc"]["pch"][2]["pch"][14]["pch"][i]["pv"])
p[key] = val

#Polling (current operation state)
if args[1] == "Get":
#Air conditioner
if args[3] == "CurrentHeaterCoolerState":
if e_A002[2] == "0": #When stopped
print(0)
elif p["p_01"] == '"0100"': #Operating in heating mode
print(2)
elif p["p_01"] == '"0200"': #Cooling
print(3)
else: #Other than stopped, heating, or cooling
print("1")
elif args[3] == "CurrentTemperature": #Current temperature
print(temp)
elif args[3] == "Active": #Current operating status
print(e_A002[2])
elif args[3] == "TargetHeaterCoolerState":
if p["p_01"] == '"0300"': #Automatic
print(0)
elif p["p_01"] == '"0100"': #Heating
print(1)
elif p["p_01"] == '"0200"': #Cooling
print(2)
elif args[3] == "CoolingThresholdTemperature":
if p["p_01"] == '"0300"': #If automatic
temp_a = int(p["p_1F"].strip('"'),16) #Convert the specified temperature to a decimal
if temp_a < 0x80: #If set to + temperature
print(temp + temp_a * 0.5)
else: ##If set to - temperature
print(temp + (temp_a - 0x100) * 0.5)
else: #If not automatic, convert the hexadecimal temperature to a decimal
print(int(p["p_02"].strip('"'), 16)/2)
elif args[3] == "HeatingThresholdTemperature":
if p["p_01"] == '"0300"':
temp_a = int(p["p_1F"].strip('"'),16)
if temp_a < 0x80:
print(temp + temp_a * 0.5)
else:
print(temp + (temp_a - 0x100) * 0.5)
else:
print(int(p["p_03"].strip('"'), 16)/2)
#Humidity
elif args[3] == "CurrentRelativeHumidity":
print(hum)
exit(0)

#Control process
if args[1] == "Set":
#Start/stop process
if args[3] == "Active":
#Start operation
if args[4] == "1":
if e_A002 == '"00"': #Currently stopped
e_A002 = '"01"'
e_3003 = '"00"'
else: #Do not process if currently running
exit(0)
#Stop process
elif args[4] == "0":
if e_A002 == '"01"': #Currently in operation
e_A002 = '"00"'
e_3003 = '"01"'
else: #Do not process if currently stopped
exit(0)

#Change operation state
elif args[3] == "TargetHeaterCoolerState":
if args[4] == "0": #Automatic
p["p_01"] = '"0300"'
elif args[4] == "1": #Heating
p["p_01"] = '"0100"'
elif args[4] == "2": #Cooling
p["p_01"] = '"0200"'
#Change cooling temperature
elif args[3] == "CoolingThresholdTemperature":
if p["p_01"] == '"0300"': #If it is automatic, convert the specified temperature to +- temperature (hexadecimal).
p["p_1F"] = "{:03x}".format(0x100 + int((float(args[4]) - temp)*2))
p["p_1F"] = '"' + p["p_1F"][-2:] + '"'
else: #If it is not automatic, convert the specified temperature to hexadecimal.
p["p_02"] = '"'+'{:02x}'.format(int(float(args[4])*2))+'"'
elif args[3] == "HeatingThresholdTemperature":
if p["p_01"] == '"0300"': #If it is automatic, convert the specified temperature to +- temperature (hexadecimal number)
p["p_1F"] = "{:03x}".format(0xff +1 + int((float(args[4]) - temp)*2))
p["p_1F"] = '"' + p["p_1F"][-2:] + '"'
else: #If it is not automatic, convert the specified temperature to hexadecimal number.
p["p_03"] = '"'+'{:02x}'.format(int(float(args[4])*2))+'"'
else: #Abnormal termination if the specified characteristic does not exist
exit(1)

#Operation mode
if p["p_01"] == '"0000"': #Blowing
param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_24","pv": '+p["p_24"]+'},{"pn": "p_25","pv": '+p["p_25"]+'},{"pn": "p_28","pv": '+p["p_28"]+'}]}]}]}]}'
elif p["p_01"] == '"0100"': #Heating
param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_03","pv": '+p["p_03"]+'},{"pn": "p_07","pv": '+p["p_07"]+'},{"pn": "p_08","pv": '+p["p_08"]+'},{"pn": "p_0A","pv": '+p["p_0A"]+'}]}]}]}}]}'
elif p["p_01"] == '"0200"': #cooling
param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_02","pv": '+p["p_02"]+'},{"pn": "p_05","pv": '+p["p_05"]+'},{"pn": "p_06","pv": '+p["p_06"]+'},{"pn": "p_09","pv": '+p["p_09"]+'},{"pn": "p_0B","pv": '+p["p_0B"]+'},{"pn": "p_0C","pv": '+p["p_0C"]+'}]}]}]}}]}'
elif p["p_01"] == '"0300"': #Automatic
param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_1F","pv": '+p["p_1F"]+'},{"pn": "p_20","pv": '+p["p_20"]+'},{"pn": "p_21","pv": '+p["p_21"]+'},{"pn": "p_26","pv": '+p["p_26"]+'}]}]}]}}]}'
elif p["p_01"] == '"0500"': #Dehumidification
param = '{"requests": [{"op": 3,"to": "/dsiot/edge/adr_0100.dgc_status","pc": {"pn": "dgc_status","pch": [{"pn": "e_1002","pch": [{"pn": "e_A002","pch": [{"pn": "p_01","pv": '+e_A002+'}]},{"pn": "e_3003","pch": [{"pn": "p_2D","pv": '+e_3003+'}]},{"pn": "e_3001","pch": [{"pn": "p_01","pv": '+p["p_01"]+'},{"pn": "p_22","pv": '+p["p_22"]+'},{"pn": "p_23","pv": '+p["p_23"]+'},{"pn": "p_27","pv": '+p["p_27"]+'},{"pn": "p_30","pv": '+p["p_30"]+'},{"pn": "p_31","pv": '+p["p_31"]+'}]}]}]}}]}'
else:
exit(1)

r = requests.post(url, param)
exit(0)

exit(1)

Operation test

Check whether the above program works with the command above. If Active is specified as CoolingThresholdTemperature or TargetHeaterCoolerState, there is no problem. Change the fourth argument to match the characteristic.

$ python3 daikin.py Set air conditioner1 Active 1

$ python3 daikin.py Set air conditioner1 Active 1

$ python3 daikin.py Set air conditioner1 Active 1

You can check from the Daikin APP whether the specified temperature and operation state have been changed.

After checking the soundness of the program, actually operate the air conditioner from Homekit and check whether it works properly.
