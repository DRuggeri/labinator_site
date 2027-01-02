---
Title: What's New?
Weight: 2
---

I didn't quite plan to turn this little mini-site into a running blog or capture a CHANGELOG, but as it turns out... I keep playing with this thing and improving it just for fun.
I haven't given any thought to the idea of versioning or generations of Labinator, so this list more or less is an ad hoc pseudo-changelog that captures realtively noteworthy additions as I work on it.

### 2026
Well, if I'm building it from the ground up, I might as well make some changes!
* New ["double decker" design](/docs/subprojects/doubledecker/) to keep physical width/depth under control. It now fits in a carryon bag.
* When asking what I should improve on Labinator, someone said, "Put LEDs on it." So I did.
* To avoid ever falling over again, the double-decker design keeps all four corners planted and tilts the upper deck.
* I noticed that Sidero Labs changed the Talos installation procedure to pull from the the image factory - but only after I saw unexpected WAN traffic while plugged in to a network. To catch this sooner, I tossed a default "airgapped" policy for every node to prevent Internet.
* Added a configurable filter for log lines going to [statusinator](/docs/subprojects/statusinator/) because being connected to a network can complain about lots of WAN blocks.
* Promoted the [reliability tester](https://github.com/DRuggeri/labinator_labwatch/tree/main/reliability-test) up to the main lab System screen so users can launch labs in a loop.
* Switched our hypervisors from a Debian general purpose live distro to Alpine's minirootfs. Going from ~400Mb OS size down to ~140Mb cut hypervisor boot times by 30 to 40 seconds.

### End of '25
Well... labinator got bumped. Literally.

{{<gallery_column folder="images/bumped/" randomize=false uniqueID="bumped" scale=100% columns="5" gap=10 showAlt=true >}}

The carnage to the lab node and screen holsters was... complete. PLA is too brittle to tolerate a fall from a cart.

* Both touch screens had the USB connector ripped clean off the board. I do not have the tools/skill to resolder these tiny joints
* Complete failure of 3 of the 6 node mounts. Partial failure of 2. Only 1 survived.
* Complete failure of all four touchscreen mounts, the router mount, and the "boss" node mount
* 1 HDMI cable bent/snapped at the connector
* Receiving end on bent HDMI calbe on the touch monitor was mangled - it was salvageable
* 1 node pretending it doesn't have a disk installed anymore - after rebuild, that node failed completely

It shall... rise again.


### Mid '25
After launching Labinator, some stuff didn't work well or at all (notably: the first on in the list below was a breaker) so I lugged the lab back to my lab so I could hack on it some more.
* Fix - Expired certs [due to not being used](../improve/#expired-certs). This thing was designed to be played with *all the time*
* Create a way to [add/change application load](../improve/#add-load) in Kubernetes
* Show more [node-specific stuff](../improve/#status-page-node-alignment) on the status page
* Fix - Dramatically [increase reliability](../improve/#boot-up-reliability) of launching labs
* Make it easier to [lug Labinator around](../models/carry-handle/)
* Squash a bunch of edge case concurrency bugs in labwatch
* Add the ability to inject network failures into the lab for optimal chaos
* Create a [Kubernetes watcher](https://github.com/DRuggeri/labinator_labwatch/commit/1894b9112b614404f0732d5cb675c9644abdfb45) so we can see pod information (like where they run)
* Stitch labwatch [directly into the OTel collector log stream](improve/#log-stream-reliability) rather than Loki
* Redesign the power wire [top](../models/power-wire-cover-top/) and [bottom](models/power-wire-cover-bottom/) mounts because the stupid [front kept falling off](https://www.youtube.com/watch?v=3m5qxZm_JqM)
* Add a watcher for LAN/WAN in and out packets and push the stats to [statusinator](../subprojects/statusinator/)