The frametime of a replay is, simply speaking, the average time between each frame of the replay. A low (< 16) average frametime is indicative of timewarp, but the number itself is not proof; you must *always* look at the frametime graph in addition to the average frametime to determine if the replay in question is timewarped.

Frametime is one of the trickiest statistics of a replay to analyze. There are numerous ways that a low frametime value could be a false positive, so you always need to look at the frametime graph before reporting to ensure that the replay is actually timewarped. This tutorial covers what legitimate, timewarped, and false positive frametime graphs look like.

## Legitimate Frametime Graphs

For a legitimate play, the graph will most often look like this:

[[https://i.imgur.com/HvrhBCw.png | width=600px]]

That is, a single peak near 16.67 (the red line), and no peaks anywhere else. The fact that the peak is near 16.67 in particular is important - that is the expected frametime for legitimate replays. This replay is legitimate.

## Timewarped Frametime Graphs

For timewarped plays, here is one common way the graph can look:

[[https://i.imgur.com/fa9xodo.png | width=600px]]

That is, a single peak significantly below the expected value of 16.67 (ignore the right hand side of the graph for now). This replay is timewarped.

## False Positive Frametime Graphs

Circleguard may tell you that a replay has low average frametime, but that's not enough to consider a replay timewarped. There are multiple ways the frametime graph can have a low average frametime and still be legitimate. These are called false positives and what follows are several kinds of false positives and how to recognize them.

### Multiple Peaks

The most common kind of false positive is if the graph has multiple peaks. For instance:

[[https://i.imgur.com/JkeV8nJ.png | width=600px]]

Even though one peak is below the expected value of 16.67, which may skew the average lower, if you sort of "average out" the two peaks, they have a combined average value of 16.67 as expected. This replay is legitimate.

Here's a really crazy one, with about 4 peaks:

[[https://i.imgur.com/oHoVPvj.png | width=600px]]

This isn't an exact science, so it's hard to be certain, but this replay is also legitimate. If you "average out" all of the peaks, it's still roughly 16.67.

### High 1-2 peak

Another common kind of false positive is when a replay has many 1 or 2 frametime frames, which causes a very high peak in the beginning of the graph:

[[https://i.imgur.com/CoP7a76.png | width=600px]]

If you ignore that first peak, then this replay has roughly the expected frametime of 16.67. This replay is legitimate.

### Others

This is not a comprehensive list of false positive types. Generally speaking, if a graph doesn't cleanly fit into the type of frametime graph described in the "Timerwaped Frametime Graphs" section, then you should be wary of reporting the user for timewarp. It's quite possible (though not certain) that it's a false positive.