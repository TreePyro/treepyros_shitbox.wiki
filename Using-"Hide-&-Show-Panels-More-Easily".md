# About
Hide & Show Panels More Easily is an E2 that can be used to make wire components invisible on any build you need. First, you need the wire components to be added. I recommend using a plate somewhere on your build that stores all the wire components.

# Setup
To set up the E2 start by spawning it somewhere on your build, it can be anywhere, then parent it **to the base model** of your build. **Do not** parent the E2 to anything else like a gate, or else it'll start to get really finnicky. See: "Why can't i turn off the buttons if i'm outside of a seat?"

Once you have the E2 placed, spawn a Wiremod Advanced Entity Marker near it. Then, with the Adv Entity Marker tool selected, right click the entity marker, and right click on the entities you want to hide using the E2. You can also select multiple entities at a time if you hold down your Sprint key. Finally, wire the E2's Entities[ARRAY] input to the advanced entity marker.

# Usage
If everything was done correctly, your wiremod components should be toggling between visible and invisible every time you press E on the E2. Now, you have a more immersive build while also being able to "pop the hood" and see all the technical components whenever you need it.

# Config
You can also configure inside the E2 whether you want the panel/components to be hidden or shown on spawn. To do this, open the E2 editor, look for the line that says "Toggle = 0", and change the number depending on how you want it to spawn. **Note:** The E2 will not hide/show entities on its own on spawn, so you need to get it into the state you wish before duping.

Have fun!