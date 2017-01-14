## Introduction

This binding makes it possible to use Untappd check-ins from your timeline in openHAB. You can display information from the last check-in in your sitemap or flash a light when a new check-in occurs. 

**This binding is still under construction!**

## Configuration

**OH1**

Add the following to your `openhab.cfg`: 

```
# Untappd username
untappd:username=<your username>

```

**OH2**

Create an `untappd.cfg` file with the following content:

```
# Untappd username
username=<your username>

```

*TODO: describe oauth flow.*

## Items

All properties refer to the latest checkin in your timeline.  

The following properties are available: 

| Property | Type | Description | 
| :------------- |:-------------| :-----|
|  checkin | Switch | Is updated to 'ON' when a new checkin occured |
|  datetime | DateTime | Date and time of checkin |
|  beer_name | String | Name of the beer |
|  beer_label | String | URL to image of beer label |
|  user | String | Complete name (first + last) |
|  label_color | Color | Avarage color of beer label |

## Examples

Items:

```
Switch 		UntappdCheckin											{untappd="checkin"}
DateTime 	UntappdCheckinDateTime  		"Checkin time [%s]"     {untappd="datetime"}
String 		UntappdBeer						"Beer [%s]"				{untappd="beer_name"}
String 		UntappdLabel											{untappd="beer_label"}
String 		UntappdUser						"User [%s]"				{untappd="user"}
Color 		UntappdLabelColor										{untappd="label_color"}

```

Sitemap:

```
sitemap default label="Main Menu"
{
	Frame label="Untappd" {
		Text item=UntappdBeer
		Text item=UntappdUser
	}
}
```

Rules:

```
rule "Flash light on new checkin and leave on for 5 minutes"
when
	Item UntappdCheckin received update ON
then
	sendCommand(BeerLamp, ON)
	Thread::sleep(1000)
	sendCommand(BeerLamp, OFF)
	Thread::sleep(1000)
	sendCommand(BeerLamp, ON)
	createTimer(now.plusMinutes(5)) [|
		sendCommand(BeerLamp, OFF)
	]
end
```

```
rule "Set Hue bulb to color of beer label of last check-in"
when
	Item UntappdLabelColor received update
then
	sendCommand(HueLivingRoom, receivedCommand)
end
```