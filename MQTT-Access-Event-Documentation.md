All access events are logged to a MQTT queue if configured. The topic and host being set in the "group" object which security nodes are assigned to.

# MQTT event format
Events are emitted in the following json format:

`{"Node": String, "Direction": String, "Misc": String, "NodeID": Integer, "DateTime": ISO8601_datetime_as_string, "user": String, "SiteStatus": String}`

# Attribute definitions
* Node = Name of the security node accessed
* Direction = Either "Enter" or "Exit"
* Misc = Either "Null" or "Naughty" if user is being auto logged out
* NodeID = Integer value set for the security node accessed
* DateTime = Date time value in ISO8601 format the access request was made
* user = Username of user making the access request
* SiteStatus = Either "Open", "Closed" or "Null" depending if the security node has the "site open" attribute set and the user is the first to enter or last to exit.

# Example
below is the output of listening on the MQTT queue for Surrey and Hampshire Makerspace for the entry and exit of a single user:

```
root@orangepizero:~# mosquitto_sub -h localhost -t "SHM" -v
SHM {"Node": "Front Door", "Direction": "Enter", "Misc": "Null", "NodeID": 1, "DateTime": "2018-01-24T16:12:58.648598", "user": "gingebot", "SiteStatus": "Open"}
SHM {"Node": "Front Door", "Direction": "Exit", "Misc": "Null", "NodeID": 1, "DateTime": "2018-01-24T16:56:41.187670", "user": "gingebot", "SiteStatus": "Closed"}
```