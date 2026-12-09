---
title: "The GameMan Control Board"
author: "itsThatCoderBoy"
description: "A board that slots into the GameMan like a Game Cartridge!"
created_at: "2026-11-23"
---

# November 23: Did Research, Started Repos, Started Journal
healp meh

Boy oh boy, another project starting! Now, my previous project didn't turn out so well - the PCB didn't work at all and I realise there were some major flaws with both my design and the idea itself. However, I have learned a lot from that process, and I have devised (mwahaha) an evil scheme:
1. Use the knowledge gained through the previous failure and the PCB design course I am taking to coem up with a better and well-designed idea & schematic.
2. Make sure to use as many of the parts that I have already gotten for the previous project (including battery).
3. Focus on DRC & ERC to make sure the PCBs will work the first time!
4. During all of this, finally start the Hack Club at school!
5. (Hopefully) Working control board! (Pleaseeee)
So far today I have started on the schematic, as well as creating the repo and forge project.

**Total time spent: ~1 Hour**
![Initial Schematic](Images/Initial%20Schem.png)

# December 8: Lots of Reading, Work on the Schematic
datasheet go brrrrrrrr

Alright! It's going pretty well. First of all, I've decided that I am going to use the CH32V203C8T6 that I already have, as I already have it and have a basic understanding of how it works. I've done some research, and found a cheap storage module for more storage (because more storage = more games). I've mainly been reading datasheets and hooking up buses. I will say, I have some trouble with finding all of the information, but with the power of Control + F, I'm getting through it! :D I've also added the reset and boot buttons to the schematic as well as the storage module and USB-C connector to the schematic and got them all wired up. I've also added a WCH Link-E connector.
I think it's going really well so far, and the main bottleneck has been research, but that's kind of the point of this, and I'm getting a lot better. I don't know if I'll get this finished before Forge ends, though. We'll se what happens.
I've started on the PCb layout, so we'll see how that goes (I have to make it so that I can assemble it after all).

**Total time spent: ~ 2.5 Hours**
![Current Schematic](Images/Schematic.png)
