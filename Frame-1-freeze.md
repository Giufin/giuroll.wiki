Most of the information contained here is related to the versions around 0.6.7 -> 0.6.10
If the fixes are successful this page is already outdated as of it's creation.

Giuroll introduced a bug where sometimes both players would be stuck on a black screen and even closing the game would not stop the clients from being stuck and exchanging packets. 

What's important is that you *can* trigger this bug without Giuroll, however, with vanilla netcode and sokuroll you have to really try to get into that state.

![Vanilla netcode being stuck on a black screen](https://github.com/Giufinn/giuroll/assets/127429396/f454ff19-d454-4ed8-aa68-1b1bed99aefb)

Here is a shorthand of my investigation into the issue. 

The issue is triggered because during this particular black screen the game completely disables any form of a main thread, instead it seems that send and receive threads are the only alive threads until either the connection is closed or a certain packet is received. There could be a main thread I missed, but considering how when you close the game window the game stats eating 100% CPU of a single core but refuses to close it's really more likely that whatever threads they are they are not really capable of doing much. 

During this black screen it's impossible to esc (allowing to do that could be a solution if the problem persists), however there is an important nuance here.

If one of the players is off the character talking screen, but the other stays there, the state of the player who's already gone is the exact same state as the bugged state. This means that effective means of taking the player out of the bugged state would likely break the characters talking screen, which is why I decided going against this sort of solution. 

Now why that bug would trigger with Giuroll? I'm not 100% sure, but I believe it came down to this. instead of having a dedicated send thread Giuroll relies on the main thread to send packets, this is not an issue but this means that we cannot validate received packets after a player is off the battle screen. This means that I couldn't really include esc being sent as a giuroll packet without running into the [Two Generals Problem](https://en.wikipedia.org/wiki/Two_Generals%27_Problem). I instead used the lobby "input" packet to signify that one of the players is waiting in the lobby. This works for the most part, except that these packets are send all the time for normal reasons, so I had to set a threshold for these packets, I chose 60.

Then, whenever that would be exceeded, a function in the battle loop, *before the main update loop* would simulate a result like esc.

This might have had the unfortunate consequence of skipping the 0th frame, which is used for initialization. In fact that 0th frame has been a problem around the start of development, I solved it by "spoofing" frame 0 packets from the opponent. 

While I'm not certain this is the cause, this is by far my best guess. 

The fix implemented across 0.6.8 - 0.6.10 involves a dedicated packet for escing, which is not checked for packet loss. In case this packet is lost the game will default to the old mechanism, with the threshold increased to 120, and if the game thread is running, upon reaching 240 lobby packets the client will attempt to disconnect. While I cannot guarantee the success of this, it works at least sometimes. 

