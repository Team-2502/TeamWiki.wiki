# Common Issues

## Driver Station says No Robot Communication

1. Check that the team number is 2502. If it isn't you can edit the team number by clicking on the cog on the bottom left.

## My linux machine refuses to connect to the robot at competition over USB/Ethernet

Chances are that your ethernet port/USB connection is set to DHCP and requires IPv6. To fix this, we change the Ethernet Port/USB connector to do Link Local Only and to Ignore IPv6 in the Network area of your control panel.