---
title: Double Decker
---

Most of the time I sunk into the new build went into a complete reimagining of the physical layout.
I know that I wanted Labinator [to be smaller](/docs/improve/#labinator-is-too-big) so I could travel with it, but that placed constraints on the build that made things... complicated.
The key constraint is that the lab had to fit in a checked bag.
Most large checked bags are 30" x 20" x 12" externally, with precious inches lost to the actual luggage itself.
This left not-a-lot of room to work with - and it is simply not possible to fit all of the components on a single board within those constraints.
Physically, the nodes themselves could fit, but there wasn't enough room for [Relayinator](/docs/subprojects/relayinator/), [Statusinator](/docs/subprojects/statusinator/), a power supply, and boss itself.
The only viable solution was to enter the third dimension!

The goal became creating a multi-layer lab board, which solves the physical fitment problem and creates entirely new logistic and design problems.

# Physical Layout
With a checked bag internal volume being the maximum size to shoot for, I went in search of a suitable bag to start with.
I picked up one from Amazon that gave me about 17" x 9" x 26" to work with.
Given that the nodes themselves and the two monitors with the [Statusinator](/docs/subprojects/statusinator/) panel took up the entirety of that space in two dimensions, I needed to design for two layers.

The first order of business was to figure out how to physically fit all of the devices on a much smaller board.
In theory, it is a much easier task since the number of square inches available to work with is much higher.
That is true, but there is also baggage that comes with such a design!
The baggage primarily comes in the form of a rigid skeleton for the second layer and wire management.
Since the nodes needed to be on the top layer and there isn't room for much of anything else up there, all of the supporting "infrastructure" has to come from the bottom layer.
This meant that (3x) power, 6x ethernet, 6x "button" wires from [Relayinator](/docs/subprojects/relayinator/), 1 USB, and 2x HDMI cables, **a total of 18**, had to find a route from the first layer to the second.

Because Labinator does aim to be maintainable, I settled on a requirement for the second layer to be able to be fully disconnected from the first.
This is (presumably) important.
With that goal set, I needed to be sure that all 18 cables can terminate in a common place so they can be unplugged if needed.
With as much wiring as I've done around my house, I was familiar and comfortable with [keystone modules](https://en.wikipedia.org/wiki/Keystone_module) so whipped up a design for the wires to [terminate together in a keystone holder](/docs/models/port-panel/).
The theory, again, was simple: do whatever is needed on the first level and terminate the connections natively on the back side of the keystone jacks, then run "fresh" wires to the second level.

With that design facet sorted, I needed then to figure out how to make the installation neat enough and not have to worry about wires getting caught or snagging on things. Industry has solved this problem many years ago by inventing [drag chains](https://en.wikipedia.org/wiki/Cable_carrier) so I grabbed a modular chain that can fit all of the wires. The layout is straight forward. The cables have "native" ends on the bottom layer, they enter the drag chain up to the top layer, and then terminate at their destination point on the top layer.

In order to maintain a clean installation, and again, to ensure maintainability, the cables coming from the bottom layer always terminate on the back side of the top layer.
That is: none of the cables pass through the board.
With that goal in mind, it meant I needed a way to terminate clean cables on the surface of the top layer while.
Keystone to the rescue again!
I designed [a panel](/docs/models/port-nodes/) that slots keystone jacks for a nice clean finish.
It is paired with a [retention plate](/docs/models/port-nodes-bottom/) that mounts on the bottom of the board and a [cap](/docs/models/port-nodes-bottom-cap/) to cover the wires entering the bottom.
To ensure I didn't go through all that trouble designing such a system only to screw up the cuts, I created a [template](/docs/models/port-panel-template/) that perfectly locates the drill holes and lines for the jigsaw.

### What I would do differently
Keystone was the right choice... but man, it was a REAL CHORE on the top layer.
Why was it so choresome?
For the most part, it was having to work in very tight spaces with connectors that don't natively mate cleanly.
The 3.5mm and 5.5mm DC jacks are designed to have wires soldered to them rather than attached with [blade connectors](https://en.wikipedia.org/wiki/FASTON_terminal).
While I could have soldered the wires in place on the back side of the board, I decided to crimp on female terminals so I could clip them onto the jack.

This turned out to be a brilliant move because I made lots of little mistakes with my wiring (swapping polarity, for example, but let's not talk about that) and I was able to unplug the cable and plug it in the right way on the back.
The major down side, though, is that this was a **ton** of crimped connections.
With all of those connections done by hand, it wasn't a matter of if a bad crimp was made... but how many there would be.
There were... several.
And chasing each one down to determine what was wrong was terrible.
My favorite was when I measured voltage on the front side, but nothing could actually flow because only a single strand of the wire was still attached.
Yep - you've got voltage, but forget about any current.

The other challenge was using 3D printed keystone jacks and mounts.
The tolerances had to be pretty tight to ensure they clipped in place, but not too tight so as to not fit into the keystone hole.
On several occasions I ended up breaking either the keystone jack itself, or sometimes a mount, while trying to insert/remove the [jacks](/docs/models/keystone-jack/) to triage what was wrong (everything from a bad jack to bad crimps to bad supplies).
Some of the fitment issues stemmed from my first prints for the [panel](/docs/models/port-nodes/) and [jacks](/docs/models/keystone-jack/) being done in PLA which was far too brittle for the job.
After switching to PETG, the tolerances weren't as perfectly dialed in as my PLA fitment tests... but by that point, I was knee deep in wiring and needed the replacement parts immediately.

#### So, how would I do it differently?
Honestly... become perfect first.
THEN just buy quality parts and use a panel mount with soldered connections.
The keystone approach ensures modularity, which was fantastic for triage/debugging what wasn't working correctly.
But I wouldn't have had to replace any bad ports if the parts themselves weren't terrible and I wouldn't have had to actually USE the blade terminals if I took a little more care during the first time wiring.
I suppose this kind of makes the case for using keystone and quick-connect connectors, but I really can't stress exactly how much... stress... the design created.

# Tilt Mechanism
{{<gallery_column folder="images/tiltmechanism/" randomize=false uniqueID="tiltmechanism" scale=100% columns="5" gap=10 showAlt=true >}}

TODO