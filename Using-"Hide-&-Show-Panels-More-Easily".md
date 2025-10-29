To set up this e2, first you'll need a plate prop that is being used to store all your wiremod components. You can also use this E2 to hide wiremod components all across your locomotive, but I recommend a plate for organization purposes.

Spawn "Hide & Show Panels More Easily" somewhere on your build, it can be anywhere, then parent it **to the base model** of your build. **Do not** parent the E2 to anything else like a gate, or else it'll start to get really finnicky. See: "Why can't i turn off the buttons if i'm outside of a seat?"

Once you have the E2 placed, spawn a Wiremod Advanced Entity Marker near it. Then, with the Adv Entity Marker tool selected, right click the entity marker, and right click on the entities you want to hide using the E2. You can also select multiple entities at a time if you hold down your Sprint key.

Finally, once you've connected all the entities you need to the advanced entity marker, wire the E2's "Entities[ARRAY]" input to the advanced entity marker, and press E on your E2 a few times. If you did everything right, the visibility of your wiremod components/wire component plate should be toggling on and off.

You can also configure inside the E2 whether you want the panel/components to be hidden or shown on spawn. To do this, open the E2 editor, look for the line that says "Toggle = 0", and change the number depending on how you want it to spawn. **Note:** The E2 will not hide/show entities on its own on spawn, so you need to get it into the state you wish before duping.

Have fun!