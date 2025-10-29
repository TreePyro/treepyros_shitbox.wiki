# About
One-Man Two Man Crew is an E2 that, in Trainbuild, allows you to take the role of both the Conductor and the Engineer, in the fact that the conductor can act as the boots on the ground while the engineer makes smaller maneuvers around a yard.

# Setup
To set up the E2, place it anywhere on your locomotive, and wire "Enable" to a toggled button that only outputs 1 if the locomotive is being used, such as Engine Run or MU_Master. Then, wire "Engineer Seat[ENTITY]" to the seat that is used when controlling the locomotive, and "Teleport" to a **Wiremod Numpad Input**. Do not wire Teleport to a Pod Controller output, since this will make you unable to teleport back to the Engineer seat after you teleport to the Conductor position.

You may also use this E2 independently of any build. To do so, simply place the E2 on the ground, wire Engineer Seat as previously instructed above, but wire both "Teleport" and "Enable" to a Wiremod Numpad Input.

**Note: Do NOT wire any of the inputs to a Wiremod Pod Controller.** Doing so may prevent you from warping back to the Engineer seat.


# Usage
Once you've finished wiring up the E2, try teleporting a little bit to get a feel of how the E2 works. Note that if you are outside of the Engineer seat, using Teleport will send you back to the Engineer seat regardless of if you previously were in the Conductor position, and warping while not in the engineer seat will always change the Conductor's position to wherever you were upon teleporting.

You can also configure various things inside the E2, such as the conductor's model, the animation they use when standing or noclipping, and whether or not the Conductor will lock the seat that they're in.

Have fun!