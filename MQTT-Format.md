This document describes the format of the topics and messages of this project.

<!-- vscode-markdown-toc -->
* 1. [Format of topics](#Formatoftopics)
* 2. [Supported sensor types](#Supportedsensortypes)
* 3. [MQTT message format per sensor type](#MQTTmessageformatpersensortype)
	* 3.1. [Door Lock](#DoorLock)
	* 3.2. [CO2](#CO2)
	* 3.3. [Color](#Color)
	* 3.4. [Lux](#Lux)
	* 3.5. [Fire place](#Fireplace)
	* 3.6. [Curtain](#Curtain)
	* 3.7. [Button](#Button)
* 4. [Example usage of topics](#Exampleusageoftopics)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->



##  1. <a name='Formatoftopics'></a>Format of topics 

Generic format: `SENSOR_TYPE/<own-id>/FUNCTION "message"`

The `<own-id>` is formatted as `<sensor-type>-<unique-id>` where the `<unique-id>` is a 4 digit hex value.
The `<sensor-type>` is defined in the format below.

##  2. <a name='Supportedsensortypes'></a>Supported sensor types
| Sensor Type      	| Update Frequency 	|
|------------------	|------------------	|
| doorlock         	| onChange         	|
| co2sensor        	| every second     	|
| colorsensor      	| every second     	|
| luxsensor        	| every second     	|
| fireplace sensor 	| onChange         	|
| curtain          	| onChange         	|
| button           	| onChange         	|

##  3. <a name='MQTTmessageformatpersensortype'></a>MQTT message format per sensor type

###  3.1. <a name='DoorLock'></a>Door Lock

####  3.1.1. <a name='Subscribesto'></a>Subscribes to
	doorLock/all/set <msg>
	doorlock/<own-id>/set <msg>

####  3.1.2. <a name='Publishesto'></a>Publishes to
	doorLock/<own-id>/status <msg>

####  3.1.3. <a name='Messages'></a>Messages
- "closed"
- "open"


###  3.2. <a name='CO2'></a>CO2 

####  3.2.1. <a name='Publishesto-1'></a>Publishes to
	co2sensor/<own-id>/status <msg>

####  3.2.2. <a name='Messages-1'></a>Messages
- `uint_16` formatted as string

###  3.3. <a name='Color'></a>Color 

####  3.3.1. <a name='Publishesto-1'></a>Publishes to
	colorsensor/<own-id>/status <msg>
####  3.3.2. <a name='Messages-1'></a>Messages
- "#RRGGBB" (e.g., `#d9d8c6`)


###  3.4. <a name='Lux'></a>Lux

####  3.4.1. <a name='Publishesto-1'></a>Publishes to
	luxsensor/<own-id>/status <msg>
####  3.4.2. <a name='Messages-1'></a>Messages
- `float` formatted as string

###  3.5. <a name='Fireplace'></a>Fire place

####  3.5.1. <a name='Subscribesto-1'></a>Subscribes to
	fireplace/all/set <msg>
	fireplace/<own-id>/set <msg>

####  3.5.2. <a name='Publishesto-1'></a>Publishes to
	fireplace/<own-id>/status <msg>
####  3.5.3. <a name='Messages-1'></a>Messages
- "#RRGGBB" (e.g., `#d9d8c6`)



###  3.6. <a name='Curtain'></a>Curtain

####  3.6.1. <a name='Subscribesto-1'></a>Subscribes to
	curtain/all/set 		<msg>
	curtain/<own-id>/set 		<msg>
####  3.6.2. <a name='Publishesto-1'></a>Publishes to
	curtain/<own-id>/status 	<msg>
####  3.6.3. <a name='Messages-1'></a>Messages
- "up"
- "down"
- "going up" (status only)
- "going down" (status only)

###  3.7. <a name='Button'></a>Button

####  3.7.1. <a name='Publishesto-1'></a>Publishes to
	button/<own-id>/status 	<msg>

#### 3.7.2. <a name='Messages-1'></a>Messages
- "pressed"
- "released"

##  4. <a name='Exampleusageoftopics'></a>Example usage of topics

- Pull up the `curtain-93a3` curtain: ´curtain/curtain-93a3/set "up"´
- Listen to the status of **a** button: ´button/+/status "up"´

###  4.1. <a name='Accessablesensors'></a>Accessable sensors
- co2sensor-0c02
- doorlock-10cb
- co2sensor-0c02
- colorsensor-8421
- luxsensor-4f23
- fireplace-f17e
- curtains-09e4
- button-9b65

###  4.2. <a name='ApplicationNotes'></a>Application Notes
- The application should allocate sensors to locations based on the sensor-id

