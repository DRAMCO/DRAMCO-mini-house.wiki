This document describes the format of the topics and messages of this project.

# Format of topics 

Generic format: `SENSOR_TYPE/<own-id>/FUNCTION "message"`

The `<own-id>` is formatted as `<sensor-type>-<unique-id>` where the `<unique-id>` is a 4 digit hex value.
The `<sensor-type>` is defined in the format below.

# Supported sensor types
- doorlock 
- co2sensor
- colorsensor
- luxsensor  
- fireplace sensor  
- curtain   
- button

# MQTT message format per sensor type

## Door Lock

### Subscribes to
	´doorLock/all/set <msg>´
	´doorlock/<own-id>/set <msg>´

### Publishes to
	´doorLock/<own-id>/status <msg>´

### Messages
- "closed"
- "open"


## CO2 

### Publishes to
	´co2sensor/<own-id>/status <msg>´

### Messages
- TODO

## Color 

### Publishes to
	´colorsensor/<own-id>/status <msg>´
### Messages
- "#RRGGBB" (e.g., `#d9d8c6`)


## Lux

### Publishes to
	´luxsensor/<own-id>/status <msg>´
### Messages
- TODO

## Fire place

### Subscribes to
	´fireplace/all/set <msg>´
	´fireplace/<own-id>/set <msg>´

### Publishes to
	´fireplace/<own-id>/status <msg>´
### Messages
- "#RRGGBB" (e.g., `#d9d8c6`)



## Curtain

### Subscribes to
	´curtain/all/set 			<msg>`
	´curtain/<own-id>/set 		<msg>´
### Publishes to
	´curtain/<own-id>/status 	<msg>´
### Messages
- "up"
- "down"

## Button

### Publishes to
	´button/<own-id>/status 	"toggled"´


# Example usage of topics

- Pull up the `curtain-93a3` curtain: ´curtain/curtain-93a3/set "up"´
- Listen to the status of **a** button: ´button/+/status "up"´

## Accessable sensors
- co2sensor-0c02
- doorlock-10cb
- co2sensor-0c02
- colorsensor-8421
- luxsensor-4f23
- fireplace-f17e
- curtains-09e4
- button-9b65

## Application Notes
- The application should allocate sensors to locations based on the sensor-id

