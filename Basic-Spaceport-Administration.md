The core of the data model is the following: **Users, Tags,Groups and Security Nodes**. A user may be active or inactive, they may have a number of tags assigned to them and the user can be given permission to access to a security node. Security nodes are assigned a group, the group defines the MQTT host and topic, allowing different security node's events to be published to different MQTT queues.

Access the spaceport web admin via: http://<spaceport IP or domain name>/admin/ of course replacing <spaceport IP or domain name> with the appropriate value.

### Adding a user
navigate to _Home › Authentication and Authorization › Users › Add user_ Where you can create the user, remember in the ACL section remember to add the allow security nodes for the user. Remember to click save.

### Giving a user access to a security node
navigate to _Home › Authentication and Authorization › Users › < Username >_ Then in the ACL section at the bottom of the page select the security node the user requires access to. Remember to click save.

### Assigning a tag to a user
navigate to _Home › Access › Tags_ as a new tag is scanned it will show up in this view with no user assigned and the date added. Click the tag UUID you would like to assign to a user, select the user and then save.

### Adding a security node
First ensure there is a valid group for the security node to be assigned to, if not create a group. Enter the name of the security groups, select "site open" if you wish for this node to be watched and have message alerts posted to MQTT if it is the first person entering of the last to leave. Click one of the save buttons, the node is created and you will see the **ID** is populated now, the ID id require when loading the firmware for the spaceport client.