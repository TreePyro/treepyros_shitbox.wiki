Buses are pretty awesome. Garry's mod not so much. Fortunately, I have made buses in gmod to perfectly cancel each other out and make the most Mid creation of all time.

Where you save the bus e2s does not matter. Put em whichever folder you like.

# Setting up Bus Stops
First of all, decide whether you only want to have 1 route on your map or multiple. Plan out whichever routes you want to run. Start placing bus stop E2s **_only after you have planned out your route!_** Of course, you can still move the stops and edit them, but it's much less a pain in the ass to go into it prepared.

If you are running only 1 route on your map, use the primitive Bus Stop E2. If you have multiple routes, use Bus Stop E2 V2.

TODO: Configuring the E2

# Setting up Bus E2
Place the bus e2 anywhere on your bus, it does not matter. Wire everything as follows:
* BusInfo[STRING] -> Whatever you are using to store the bus' information.
* PassengerSeats[ARRAY] -> (For simfphys) The PassengerSeats[ARRAY] output; (For propbuilds) a wiremod Adv Entity Marker that is linked to all passenger pods.
* Bus[ENTITY] -> The base prop for your bus.
* Driver[ENTITY] -> (For simfphys) Driver[ENTITY] output; (For propbuilds) Pod controller's Driver[ENTITY] output
* DriverSeat[ENTITY] -> The seat that the driver sits in (Note: NOT a Pod Controller). Simfphys has a respective output.
* DisableStops -> Optional toggle button

And of course, you can wire stuff _from_ the bus E2 to various components, although completely cosmetic.
* Output[STRING] -> Destination signs
* RequestOutput[STRING] -> A wire text screen inside the bus that tells passengers whether or not they can request a stop
* BusID[STRING] -> Whatever you need it for? (NOTE: This variable is entirely internal)
* StopRequest -> Anything that needs to know whether or not a passenger has requested a stop. Wiremod Indicator recommended.
* PassengerCount -> Shows how many passengers are in the bus. (DOES NOT ACCOUNT FOR PLAYER PASSENGERS)
* MPH -> You know the drill.

Once everything is wired up, and you have planned out a route with its bus stops placed, you are good to go.

# Setting BusInfo[STRING]
The bus E2 processes information in a very particular way. BusInfo is usually set in several segments with "/" in between. Example, according to [this network](https://media.discordapp.net/attachments/574794483498090508/1407640736848937005/image.png?ex=68b60058&is=68b4aed8&hm=e82728d37fdf3f8d22a8723fd4f52603e4a6481d3c29fa78a8131bbe759cf1f6&=&format=webp&quality=lossless&width=1187&height=933), a #2 bus heading to Thunder's Bane that just left Dragon's Rock would have the following set as their BusInfo:
* "SB 2/BTLN TBane/via Park 'n' Ride"

The first segment tells the NPC passengers which bus you're driving, and the following segments are displayed on the destination board in intervals of 2 seconds. If you have no destination board, the 1st segment is all you need. 

You should also not have any "/" at the end of BusInfo, as this will create a 2 second time space where nothing is on the destination board.

# Picking up passengers
NPC Passengers will appear around bus stops according to their respective config. Be sure to pick them up whenever you can, or else why even bother using these e2s?

* Primitive Bus Stop E2
If you are using the primitive Bus Stop E2, you can pick up passengers by exiting the bus, pressing E on the bus stop e2, re-entering the bus' driver seat, and using the ".busadd" command. You should add passengers depending on how many passengers the bus e2 tells you you've picked up (E.G. if the bus stop E2 says you picked up 4 passengers, then type ".busadd 4" in chat) **REMEMBER:** Commands DO NOT WORK unless you are INSIDE the driver's seat of the bus.

* Bus Stop E2 V2
If you are using Bus Stop E2 V2, you can simply pick up passengers by driving your bus within 512 units of the bus stop and using the ".pickup" command. This will automatically remove the passengers from the stop and put them in your bus. Note that depending on your configuration, some passengers may choose not to board the bus. Continue to the next stop if this happens.

# No-Stop Zones
Of course, let's mention something you'll be doing between stops in between the Picking Up and Dropping Off sections.

It is inevitable that some of your routes may have longer stretches of road between bus stops. Combine that with the fact that the chance increases of a stop request the longer you travel, it can result in passengers always requesting to get off at a stop that may not be important at all. In this case, you have the ability to disable stop requests to prevent passengers from creating unnecessary stop requests, even players.

Disabling stop requests can be done by activating a toggled button that is wired to the bus e2's "DisableStops" input. On simfphys vehicles, I recommend using the "Foglights" output for disabling stop requests.

# Dropping off passengers
You can drop off passengers by using the ".busstop" command. This works regardless of which Bus Stop E2 you're using. You can also add a number at the end of the command to better control the maximum number of people that can exit the bus.

The formula for the amount of people that leave the bus is abs(ceil(random(1,6)*((X+1)/2))), where X is the number you provide in the command.

* ".busstop -1" (Range 0-1): I like to use for scheduled stops that aren't so busy. Also for when an onbard player requests a stop. The E2 will hint you if a stop request is from a player instead of an NPC.
* ".busstop 0" (Range 1-3): This is the default if you do not provide a number. Usually for the common bus stop with no busy locations nearby.
* ".busstop 1" (Range 1-6): For the slightly busier bus stops, usually shopping areas or big businesses.
* ".busstop 2" (Range 2-9): Train stations, termini, etc
* ".busstop 3" (Range 2-12): Terminating station for a bus
* ".busstop 4" (Range 3-15): You shouldn't need this unless you !Really! wanna get people off your bus.

Of course, for the touch of realism, you should also factor in how many passengers you have onboard and where some of them got on to better decide how many should get off at any given stop. For example, someone who boarded the bus a small distance away from the terminating station may want to stay on the bus to travel the other direction.

# Pre-planned routes via config
Be sure to refer to both this and the available ssg2 bus config to get an idea of how to configure a bus network

Begin by making a new e2 from scratch and creating a Locations table. Each entry of this table should be a string, containing 3 segments seperated by a "/" in a similar manner to BusInfo.

1st segment - Visible name, what gets displayed when announcing an upcoming stop
2st segment - First line of destination board (Note that Bus E2 will include the route's number on its own)
3rd segment - Second line of destination board

For example, the Dragon's Rock train station is configured as such inside the sunsetgulch2 config:

```"BTLN Dragon's Rock;connections to routes 2, 16, and BTLN Trains/BTLN/Dragon's Rock"```

Once you have all your locations written down, you can start writing down the routes.
Create a Routes table. Every entry to this table should have its index set to whatever route you want to plan out.

Then, you can have each entry of the bus route set to entries from the Locations table.

Example configuration:

```Locations = table(
    "BTLN Dragon's Rock/BTLN/Dragon's Rock",
    "Sandstone Power Park 'n' Ride/Sandstone/Park 'n' Ride",
    "BTLN Thunder's Bane/BTLN/Thunder's Bane"
)

Routes["NB 36",table] = table(
    Locations[1,string],
    Locations[2,string],
    Locations[3,string]
)```