# About FEC 427 Cab Seat E2
I'm just gonna refer to it as the Cab Seat E2 from here on.

Cab Seat E2 can be used for 2 different functions:
1. Warp from stepladder seats to any wired cab seat
2. Kick players out of cab seats if you are the owner of the E2

And so far, it is probably the most simple E2 on this github. Thank god.

# Set-up

Simply place the E2 on your locomotive and wire Engineer, Conductor, and Brakeman to the respective seat entities, keeping in mind that you can skip out on wiring seats that aren't present. That's all the setup that's _required_, but do note that the two features this E2 offers are optional and will be detailed below, per feature.

### Kick players out of cab seats
1. Ensure that Engineer, Conductor, and Brakeman are wired correctly. Note: You do not have to wire seats that are absent.
2. Press E on occupied seats to remove the player from them. (Only the owner of the E2 can do this!)
* Note: You can also hold E down to enter the seat right as they're being ejected.

### Warp from stepladder seats to cab seats
1. Ensure that Engineer, Conductor, and Brakeman are wired correctly. Note: You do not have to wire seats that are absent.
2. Spawn a wire Advanced Entity Marker anywhere on your locomotive, and link it to all stepladder seats on your build.
3. From Cab Seat E2, wire the Stepseats[ARRAY] input to the advanced entity marker's Entities[ARRAY] output.
4. Press 1 for Engineer seat, 2 for Conductor seat, and 3 for Brakeman seat.
*  Note: If the owner attempts to warp to an occupied seat, it will eject the player occupying the seat. If anyone else tries, they won't be warped and will instead be informed that the seat is occupied.

### Compatability with "Hide & Show Panels"
This E2 can work in conjunction with "Hide & Show Panels" in the following manner:
* You can wire Stepseats[ARRAY] to the same Advanced Entity Marker that Hide & Show Panels' Entities[ARRAY] is wired to