## Frequently Asked Questions

### What is Avara?

Avara is an action shooter! In Avara you control a walking tank drone from first- or third-person perspective. Your objective is to eliminate the enemy using your onboard plasma cannons and combo grenade/smart missile launcher.

Avara was released in 1996 for Apple Macintosh. This project is a port of the open source code released in 2017. For more see [[A Short History of Avara]].

### What is Avaraline?

The "-line" part stands for Hotline. Avaraline was one of two fan-run Avara Hotline servers. The group of people behind Avaraline have stuck together (mostly) since the 90s. Nearly everyone built engineering careers of some kind. Avaraline makes up the majority of contributors to the project currently. You can still find Avaraline on [IRC](irc://avaraline.net:6667/development) and [Discord](https://discord.gg/yw5qnBtJd5) (for now).

### Why hasn't there been a release since (insert years ago date)?

The project is NOT dead, I promise! The release mess is due to some tech debt in our CI/CD process via Github Actions. Basically, instead of releases, we do a build every time there are commits to main, and the same release gets updated with a new artifact. 

Versioning and releases are in the works, but for now we base everything off of the commit hash of the tip of the `main` branch. There have been improvements to this area, including [[Release Notes]] and a [tag](https://github.com/avaraline/Avara/releases/tag/stable) for what we consider a stable version of the game (which will eventually become the release tag).

### Don't make me think, how do I download it?

For Windows/MacOS: [Go to the nightly release page](https://github.com/avaraline/Avara/releases/tag/0.7.0-nightly.20201230) and open the Assets drop down (if it isn't already open). Grab the file for your platform: `Avara-<platform>-Nightly-<date>-<version>.zip`. This is as simple as we can make it at this time.

### OK, I downloaded this thing, what do I do now?

When you open Avara for the first time you will be presented with a number of floating windows inside the game window. These windows partially emulate the original interface for Avara (a replacement interface is in the works). A level will load by default and the view will fly around the empty level in the background.

![Labelled screenshot of the Avara interface](https://img.avara.gg/uploads/original/24/11/b28f89b011b7e9557bb0ce1c7ab7.jpg)

If one just wants to jump into a game quickly to see what it is like, you can immediately press the "Start/Ready" button in the "Levels" window. This will drop you into the loaded level in solo mode. But before you do, note how to pause or abort the game: Escape and the 0 key respectively by default.

Before one goes online, one should change their name: find the "Player" window, which should be the first window in the upper left, and double-click "Unnamed Player" to select-all, then one can type one's preferred moniker.

To go online, use the "Refresh" button in the "Tracker" window to show currently online game servers. If one is present, a "Join" button will be shown on the right hand side, and you can click this to join into a game.

After you join, other players on the server will be shown in the "Roster" window. Focus (click inside) this window to chat in-between games. To change your team color, click your name in the roster to get a drop-down.

If there are no game servers available, you can use the "Server" window to host one. The top text field is the optional title of your game server, the second field is the optional password, and the third button will start a game server. The checkbox for "Register With Tracker" should be checked by default. If you check this box and host a server, a notification will go out to other players that you want to play, and you should see some people join up if it is a reasonable US hour. Alternatively, you can uncheck the "Register With Tracker" box to make a private server that you must invite people to via your public IP address.

The "Server" window also hosts two important controls: one for Latency Tolerance or LT, and one for the framerate of the game.

Latency Tolerance is Avara's method of lag compensation. This is a factor by which local inputs are delayed so that input frames of other players with slower connections have time to arrive. Usually you want to leave Auto-LT enabled, but for continental US players, you can clamp it to 1.00 or 2.00. 

You can adjust the framerate to 64 ms to see the way that Classic Avara played in 1996. Then switch back to 16 ms for that 60fps feel.

### That was too much.

TL;DR: Find the "Start/Ready" button and click it! Use WASD to walk around and click to shoot! Use Esc to pause!

## Contributing

Would you like to help Avaraline build the open-source Avara? The game is built with C++, but the repo contains a fair bit of Python as well. See [[Build instructions]]. It would be swell if you could join us on [IRC](irc://avaraline.net:6667/development) and/or [Discord](https://discord.gg/yw5qnBtJd5) for discussion. Some quick ground rules:

* All patches must go through Pull Requests and pass the test suite
* Absolutely no LLM-generated content is allowed: no exceptions, no litigation
* Golden Rule: Project contributors must be courteous and show respect for marginalized peoples and other contributors/users
* No racism, fascism, sexism, or other exclusionary intolerance is acceptable in any way

Note that we are a small project with limited resources. Formal organization policy and CoC is still TBD.

