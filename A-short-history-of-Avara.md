See the [20th Anniversary stream by ScarletSwordfish](https://www.youtube.com/watch?t=261&v=SKY1UJnzd9A) to see the original game being played and examined in detail!

### Prehistory

Avara dates back to 1992. Juri Munkki, an interactive media design student at Helsinki University of Technology, studied computer science, with a particular focus in 3D graphics. He [published a clone of Tempest called Arashi for the Apple Macintosh](https://groups.google.com/g/comp.sys.mac.games/c/FSC8ZxCQXg0/m/OEjRW5ED6dUJ). 

At university, Juri built a [binary space partitioning](https://en.wikipedia.org/wiki/Binary_space_partitioning) library for the Macintosh. Invented in 1969, BSP is one way to organize the data required to display a three dimensional model on a two dimensional screen. Juri studied an example from the popular Graphics Gems textbook, and re-implemented the algorithm using [Motorola 68k](https://en.wikipedia.org/wiki/Motorola_68000) assembly and [THINK's LightSpeed C compiler](https://en.wikipedia.org/wiki/THINK_C).

In 1994, Munkki started to network with several other game developers via Usenet, notably Stuart Cheshire (developer of Bolo) and Andrew Welch (president of Ambrosia Software). Juri built and published [a demo of the BSP library for the Macintosh](https://groups.google.com/g/comp.sys.mac.games/c/CJuvUb9EOQA/m/A3n-WEbRLeYJ) to `comp.sys.mac.games` in October 1994. Another demo mailed around included custom scenery built from this BSP data, the player drove a tank around in a fully 3D environment.

For a bit of context, this was two years *before* [Quake was released](https://en.wikipedia.org/wiki/Quake_(video_game)), which is one of the earlier commercially successful software titles to utilize the BSP algorithm for drawing models. Avara was a cutting edge use of the hardware available at the time. The prototype for Avara's codebase had started off on Juri's [PowerBook 180](https://en.wikipedia.org/wiki/PowerBook_180), a 33Mhz system that had a four color grayscale screen, and continued to be built and tested there, even after Avara's commercial release later in 1996. The renderer was fully implemented in software, and didn't require expensive 3D hardware.

Obviously, several developers were interested in his demo. Juri wrote more experiments to show developers and publishers, one included a Battlezone-type game with the aforementioned tanks. Juri posted demos of his games frequently to Usenet, often including the full source code, which was quite rare in the early Macintosh development community. Eventually he got in touch with Andrew Welch of Ambrosia Software, who became the publisher for Avara.

### Ambrosia Software

Welch was interested in online multiplayer games as well, as a fellow denizen of the Macintosh gaming and development Usenet mailing lists. He encouraged Juri to work up a complete game from his demos, playable over the network. 

Juri was able to hack lockstep networked multiplayer together in the span of a few weeks early in 1996, eventually improving it to the point of being able to play a trans-Atlantic game with Andrew via modem. Juri wrote a paper on designing networked multiplayer games in 1997, espousing many core problems with latency in games, years before computers were fast enough to run many of [the current best practice algorithms used to address latency](https://gafferongames.com/categories/game-networking/). 

Avara released with networked multiplayer over UDP, a full single player campaign, a [Welch-authored mythology-themed multiplayer set](https://github.com/avaraline/Avara/blob/49ff8df0883423958ae656b3432042191bbf3fff/levels/berserkir-fury/alf/forseti.alf#L2), [level editing and modding documentation](https://github.com/avaraline/Avara/wiki/Avara-Level-Design-Manual), and all of the [original](https://github.com/jmunkki/Avara/tree/master/dxf) [assets](https://github.com/jmunkki/Avara/tree/master/sound) that Juri created for the game. Though 

Despite this, Ambrosia's 1996 release of Avara was not successful shareware. Though impressive, Avara's graphics were compared to other games of the time, including Quake, which came out the same year for PC as technology rapidly advanced. The exact number of licenses Ambrosia sold is not known, but the membership of ASW's Avara forums rarely indicated more than a hundred active players. Though it was in the process of exploding, the late 90s was a smaller market for gaming in general. The Macintosh specific gaming community has always been a niche itself. Though it was a fantastic value at $25, Avara was quickly overshadowed within Ambrosia's own marketing by their more successful titles.

### Community

Juri and many others played often for a couple of years. A small community of dedicated fans held on to the game for much longer. Around 2001, there were several active forums, level design communities, guilds, and a ladder that was active until 2003. There were even Hotline servers dedicated to Avara, one of which eventually became the Avaraline community.

It was around this time that Mac OS X was released. Avara was technically supported under the Classic emulation environment, but only barely--certain mouse code simply did not work the same, and greatly hindered gameplay. Ambrosia released a point update to the game, an attempt at fixing some of the issues with Classic emulation.

This massively shrunk the small community as players steadily upgraded their computers and were unable to run the game. After Mac OS X 10.4.11, the Classic environment was removed, and third party software was required to emulate a Mac OS 9 environment.

From 2005 onward, the game rarely saw more than a few players online at any single moment. Small groups of folks willing to retain Apple hardware capable of running Mac OS 9 kept Avara alive for as long as they could.

### Open source

By 2015, it was clear that Ambrosia Software had gone defunct. Their main forum and several other parts of their website went offline. The official Avara tracker, which was pretty much the only way to meet other players online, was taken down. In late 2018 [Ambrosia SW was finally closed down completely](https://lifeandtimes.games/episodes/files/pax-aus-19-ambrosia-sw-talk).

However, in 2017 Avaraline reached out to Juri asking for a copy of the source of the game. Juri was able to get clearance from ASW to release the source code and [posted it on Github in winter of that year](https://github.com/jmunkki/Avara).

Our small group has [seen](https://github.com/rherriman/javara) [several](https://github.com/avaraline/pavara) [attempts](https://github.com/assertivist/vastan-unity) to rewrite the game for modern systems since 2010. With the original source and clearance from ASW, Avaraline's Dan Watson was able to port the game to modern C++ and get it running using SDL.

Now that the game can run on modern computers, Avaraline is trying to reconnect with as many of the old Avara fans as possible, to let them know that 25 years later, one of their favorite games lives on (and even plays on Windows/Linux)! At the same time, we hope to bring some baseline improvements to the way Avara plays and invite new players to join us.