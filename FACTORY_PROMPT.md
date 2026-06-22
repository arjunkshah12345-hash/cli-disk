# Loopy — build turn 1

## Product idea
Make a super-silly simple CLI that I can run in the root of my entire computer and see what is taking up the most disk space, and then get recommendations on what to delete. Add some really nice ASCII animations and like a banner and stuff. Make the UI/UX really good.

## Brand (Nebius)
- **Product:** Space Scout
- **Tagline:** Find wasted space
- Use in README, CLI, and user-facing copy.


## Build plan
Given the 3-turn budget, we need to create a ruthlessly minimal MVP that focuses on the core path only and defers polish. Here's a 5-step plan to achieve this:

1. **Choose a suitable CLI tool**: Select a CLI tool like `ncdu` that can help find large files and directories. This tool is interactive and provides a simple way to navigate and delete files.
2. **Install the CLI tool**: Install `ncdu` using `sudo apt install ncdu`. This will provide the basic functionality for disk usage analysis.
3. **Create a basic script**: Create a simple bash script that runs `ncdu` with the root directory as an argument, e.g., `sudo ncdu -x /`. This will allow the user to analyze disk usage and delete files.
4. **Add basic recommendations**: Modify the script to provide basic recommendations for deletion, such as identifying large files and directories. This can be done using `du` commands, e.g., `du -h / | grep '[0-9\.]\+G'`.
5. **Ship the minimal MVP**: Package the script and the `ncdu` installation command into a single executable or installer, and ship the minimal MVP. This will provide the core functionality for disk usage analysis and deletion, albeit without the polish and ASCII animations.

Note that this plan defers the implementation of ASCII animations, banners, and advanced UI/UX features, focusing solely on delivering a functional MVP within the 3-turn budget.

## Context (compressed)
## Tavily: Make a super-silly simple CLI that I can run in the root of my entire computer and see what is taking up the most disk space, and then get recommendations on what to delete. Add some really nice ASCII animations and like a banner and stuff. Make the UI/UX really good.
**Synthesis:** Use `ncdu` for a simple CLI disk usage tool with ASCII animations. It's interactive and helps find large files. Install with `sudo apt install ncdu`.

### [1] Generate disk usage graphs/charts with CLI only tools in Linux
https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux
1 1 1 silver badge

 asked Sep 2, 2008 at 21:33

Image 2: nybergh's user avatar

nybergh

221 1 1 gold badge 3 3 silver badges 9 9 bronze badges

Add a comment|



If some ASCII chars are "graphical" enough for you, I can recommend ncdu. It is a very nice interactive CLI tool, which helps me a lot to step down large directories without doing cd bigdir ; du -hs over and over again.

Share

Improve this answer

 Follow 

 answered Aug 21, 2009 at 19:58

 user160879

 Sign up to request clarification or add additional context in comments. 

## 1 Comment

Add a comment

Image 3

barrymac

barrymacOver a year ago

+1 The perfect enhancement for remote du -sh ing! Love this tool, super fast usage and deleting workflows as well!

2012-03-08T17:40:59.45Z+00:00

0

Reply

   Copy link [...] That'll make a simple ascii graph of the disc usage. I _really really_ don't recommend you use something like this. Why? The log file will get bigger, and bigger, and bigger. The graph will get progressively slower to graph. RRDTool uses a rolling-database system to store it's data, so the file will never get bigger than about 50-100KB, and it's consistently quick to graph as the file is a fixed length.


### [2] Is there any software for visual display of disk space? - Ask Ubuntu
https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space
# Is there any software for visual display of disk space?

I'm looking for an application which allows me to see what is consuming the most disk space and also to delete the files from there.

Zanna's user avatar
empedokles's user avatar

## 7 Answers 7

My personal favorite is GNOME Disk Usage Analyzer (baobab):

baobab screenshot

baobab screenshot

You can install it with

`sudo apt install baobab`

Select any file from the table on the left side to move it to trash on right click.

enter image description here

enter image description here
jobukkit's user avatar
terdon's user avatar
`disk`
`move to rubbish bin` [...] and looks like GNOME Disk Usage Analyzer - see screenshot below

<code>mate-disk-usage-analyzer</code> on Ubuntu MATE 16.04.6 LTS

<code>mate-disk-usage-analyzer</code> on Ubuntu MATE 16.04.6 LTS
N0rbert's user avatar

## You must log in to answer this question.

Start asking to get answers

Find the answer to your question by asking.

Explore related questions

See similar questions with these tags.

### Linked

### Related

#### Hot Network Questions

# Subscribe to RSS

To subscribe to this RSS feed, copy and paste this URL into your RSS reader.

##### Ask Ubunt

### [3] Byron/dua-cli: View disk space usage and delete unwanted data, fast.


The help screen can be localized via the standard POSIX locale environment variables, in the
usual order of precedence `LC_ALL` > `LC_MESSAGES` > `LANG`. English is the default; currently


### Configuration

`dua` can read an optional configuration file from your OS-specific config directory:





# And if you don't need a terminal user interface (most compatible)
# Compiles on most platforms, with terminal user interface



#### VoidLinux


### [4] Tracking down where disk space has gone on Linux?
https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux
The output of the "ncdu" program. The output is listing files in /usr/portage/distfiles in descending size order, with the file size and name. The user is in the middle of deleting the 239.1 MiB "firefox-57.0.source.tar.xz" file, as it is superceded by the 239.4 MiB "firefox-57.0.1.source.tar.xz" later version.

Don't go straight to `du /`. Use `df` to find the partition that's hurting you, and then try `du` commands.


One I like to try is

`# U.S.
du -h <dir> | grep '[0-9\.]\+G'
# Others
du -h <dir> | grep '[0-9\,]\+G'` [...] Stephen Kitt's user avatar

## 40 Answers 40

Try `ncdu`, an excellent command-line disk usage analyser:


The output of the "ncdu" program. The output is listing files in /usr/portage/distfiles in descending size order, with the file size and name. The user is in the middle of deleting the 239.1 MiB "firefox-57.0.source.tar.xz" file, as it is superceded by the 239.4 MiB "firefox-57.0.1.source.tar.xz" later version. [...] (FileLight and KDirStat are ideal for GUI.)


### [5] My Favorite Command Line Tools - dalanmiller
`cat` is one of the most useful tools of the command line and `bat` just brings it into the modern era with syntax higlighting and some other neat tidbits. Just alias `cat` to `bat` and don't look back. My only recommendation would be to make line numbers not present by default!

# `dua`

GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast.

View disk space usage and delete unwanted data, fast. - GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast.

GitHubByron [...] Very useful tool for drilling into what is taking up space. I used DaisyDisk for an annoyingly long time longing for the same experience as WinDirStat on Mac. `ncdu` has become my main tool for figuring out space issues or unexpected directory growth on any of my machines.

# `restic`




> restic is a backup program that is fast, efficient and secure.



### [6] GitHub - toolleeo/awesome-cli-apps-in-a-csv
   erdtree - A multithreaded file-tree visualizer and disk usage analyzer.
   gdu - Pretty fast disk usage analyzer written in Go. Gdu is intended primarily for SSD disks where it can fully utilize parallel processing. However, HDDs work as well, but the performance gain is not so huge.
   mac-storage-manager - A cross‑platform CLI for macOS & Linux that reclaims disk space by identifying and removing large apps and associated files, with multi‑language interface (40+ translations), robust logging, and seamless Homebrew integration (macOS) for a safe, interactive cleanup experience. [...] ##  - a Perl script that calls `du` and displays a pretty histogram with optional colors allowing to immediately see the directories which take most disk space.
   dfc - Report file system space usage information with style.
   diskonaut - Terminal disk space navigator that traverse the file-system with a TUI interface.
   diskroaster - Multi-threaded disk testing utility that writes and verifies data on a raw disk device (designed to stress-test h

### [7] Beautifying your programs


 

> Summary

There are many ways to style CLI’s ( Command Line Interface ) based applications, however it all depends on your program. While the flow of logical processing and understanding will not change the understanding and design will. This is just a unique way to make your tools or frameworks nicer, you do not always need a nice beautiful banner but it really does build real world experience when in the future you may need to build TUI based applications or even GUI’s like the one below.



















Dec 10, 2025 [...] like the ascii banner in caster. Here are a few things that can make your banners more modern. [...] # Beautifying your programs. This article talks about understanding… | by Totally_Not_A_Haxxer | Medium





 based applications ONLY, the logic flow of design will fall for anything but as far as colors, hexes and repositories / tools go it will be for only CLI based applications. Ofc you can fit ASCII

### [8] Visualize Your Disk Space Usage with WinDirStat - YouTube
that, it highlights with a white box all of them so I can then click and see what they are, like 
here's a Windows Server data center DVD, etc. So you can delete files that you know for 
system files because that can cause your system not to work properly. So as you can 
see, you can quickly get your space back on your computer and just at a glance know 
what's hogging all the space. Hopefully, this program will let you get back lots of room on 
your computer quick. And if you like this video, please give the video a like 
and subscribe to my channel, and I plan on making more in the future. 
Thank you so much, and have an awesome day!  :) [...] 27 comments
### Transcript:
know of to find and delete really large files on your hard drive that you might not even need. 
It's quite simple. Open a web browser like Google Chrome, and in the address bar at the very top, 
type 'windirstat.net' and push Enter. You should reach a web page that looks like this. Click 
on the 'permanent links' on the left column, and then underneath 'current installer,' click on 

---

## Firecrawl deep research (via Composio)

### shell - Generate disk usage graphs/charts with CLI only tools in Linux - Stack Overflow

[dismiss](https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux# "dismiss")

##### Collectives™ on Stack Overflow

Find centralized, trusted content and collaborate around the technologies you use most.




Bring the best of human thought and AI automation together at your work.


# [Generate disk usage graphs/charts with CLI only tools in Linux](https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux)



Modified [8 years, 3 months ago](https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux?lastactivity "2018-03-21 06:06:39Z")



This question shows research effort; it is useful and clear






[In this question](https://stackoverflow.com/questions/32230/tracking-down-where-disk-space-has-gone-on-linux) someone asked for ways to display disk usage in Linux. I'd like to take this one step further down the cli-path... how about a shell script that takes the output from something like a reasonable answer to the previous question and generates a graph/chart from it (output in a png file or something)? This may be a bit too much code to ask for in a regular question, but my guess is that someone already has a oneliner laying around somewhere...

- [disk](https://stackover

### gnome - Is there any software for visual display of disk space? - Ask Ubuntu
- [More ›](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space#)



[dismiss](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space# "dismiss")



Bring the best of human thought and AI automation together at your work.


# [Is there any software for visual display of disk space?](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space)



Modified [10 months ago](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space?lastactivity "2025-08-05 16:04:25Z")



This question shows research effort; it is useful and clear






I'm looking for an application which allows me to see what is consuming the most disk space and also _to delete the files_ from there.





### GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast. · GitHub
[Skip to content](https://github.com/byron/dua-cli#start-of-content)












## Folders and files

| ## Latest commit<br>[![Byron](https://avatars.githubusercontent.com/u/63622?v=4&size=40)](https://github.com/Byron)[Byron](https://github.com/Byron/dua-cli/commits?author=Byron)<br>[Release dua-cli v2.37.0](https://github.com/Byron/dua-cli/commit/41a21e6f36ba69357b836b48a81ee5e60ce95c4e)<br>failure<br>14 hours agoJun 21, 2026<br>[41a21e6](https://github.com/Byron/dua-cli/commit/41a21e6f36ba69357b836b48a81ee5e60ce95c4e) · 14 hours agoJun 21, 2026<br>## History<br>[1,113 Commits](https://github.com/Byron/dua-cli/commits/main/) <br>Open commit details<br>[View commit history for this file.](https://github.com/Byron/dua-cli/commits/main/) 1,113 Commits |

### command line - Tracking down where disk space has gone on Linux? - Unix & Linux Stack Exchange


[dismiss](https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux# "dismiss")



Bring the best of human thought and AI automation together at your work.


# [Tracking down where disk space has gone on Linux?](https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux)



Modified [3 years, 1 month ago](https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux?lastactivity "2023-05-12 14:43:58Z")



This question shows research effort; it is useful and clear







in more subtle cases and then had to trawl through the output.

I'd prefer a command line solution which relies on standard Linux commands since I have to administer quite a few systems and installing new software is a hassle (especially when out of disk space!)

- [disk-usage](https://unix.stackexchange.com/questions/tagged/disk-usage "show questions tagged 'disk-usage'")




### My Favorite Command Line Tools

Over the course of years using the command line, I've found some handy tools. This list is to remember everything I've collected thus far.

- `2021-05-26` \- Added `bat`, `hyperfine`, `mtr`, and `ncdu`
- `2021-08-12` \- Added `xsv` and `restic`
- `2023-04-17` \- Added `dua` and `dust`
- `2024-05-19` \- Added `hwatch`

```bash
# I trust you just let me install everything

brew install \
    bat \
    dua \
    hwatch \
    hyperfine \
    mtr \
    ncdu \
    restic \
    xsv
```

Quick copypasta to install all the below mentioned CLI tools

# `bat`

[sharkdp/bat\\
\\
A cat(1) clone with wings. Contribute to sharkdp/bat development by creating an account on GitHub.\\
\\
![](https://github.githubassets.com/favicons/favicon.svg)GitHubsharkdp\\
\\
![](https://repository-images.githubusercontent.com/130464961/20727580-dd13-11e9-8f03-0789a00a3b64)](https://github.com/sharkdp/bat)

> A _cat(1)_ clone with syntax highlighting and Git integration.

`cat` is one of the most useful tools of the command line and `bat` just brings it into the modern era with syntax higlighting and some other neat tidbits. Just alias `cat` to `bat` and don't look back. My only recommendation would be to make line numbers not present by default!

# `dua`

[GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast.\\
\\
View disk space usage and delete unwanted data, fast. - GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast.\\
\\
![](https://github.com/fluidicon.png)GitHubByron\\
\\
![](https://opengraph.githubassets.com/369bdaeee13e19ffde1fe9e326bede605630f6c8f7df8059fe22822d8309a049/Byron/dua-cli)](https://github.com/Byron/dua-cli)

> **dua** (-\> _Disk Usage Analyzer_) is a tool to conveniently learn about the usage of disk space of a given directory. It's parallel by default and will max out your SSD, providing relevant information as fast as possible. Optionally delete superfluous data, and do so more quickly than `rm`.

With limited hard drive space one often wants to take stock of what currently is taking up all the space and remove the things you no longer want. `dua` is great in that it allows you easily see what is taking up space in a filesystem directory and then create a temporary list of things to remove them. It's the first thing I reach for when disk space becomes a problem.

`ncdu` is a close and more well-known second here, but

---

## Github
Connected via Composio - account ready.

---

## Linear
Connected via Composio - account ready.

---

## Firecrawl
Connected via Composio - account ready.

---

## Gmail
Connected via Composio - account ready.

---

## Plan
Given the 3-turn budget, we need to create a ruthlessly minimal MVP that focuses on the core path only and defers polish. Here's a 5-step plan to achieve this:

1. **Choose a suitable CLI tool**: Select a CLI tool like `ncdu` that can help find large files and directories. This tool is interactive and provides a simple way to navigate and delete files.
2. **Install the CLI tool**: Install `ncdu` using `sudo apt install ncdu`. This will provide the basic functionality for disk usage analysis.
3. **Create a basic script**: Create a simple bash script that runs `ncdu` with the root directory as an argument, e.g., `sudo ncdu -x /`. This will allow the user to analyze disk usage and delete files.
4. **Add basic recommendations**: Modify the script to provide basic recommendations for deletion, such as identifying large files and directories. This can be done using `du` commands, e.g., `du -h / | grep '[0-9\.]\+G'`.
5. **Ship the minimal MVP**: Package the script and the `ncdu` installation command into a single executable or installer, and ship the minimal MVP. This will provide the core functionality for disk usage analysis and deletion, albeit without the polish and ASCII animations.

Note that this plan defers the implementation of ASCII animations, banners, and advanced UI/UX features, focusing solely on delivering a functional MVP within the 3-turn budget.

---

## Product brand (Nebius)
- **Product name:** Space Scout
- **Tagline:** Find wasted space
- **GitHub repo slug:** diskit
- Use this brand in README, CLI name, package metadata, and user-facing copy.

---

## Project tracking (Composio)
**Linear project:** https://linear.app/dihsign/project/disk-space-analyzer-9d336f416e06
**GitHub repo:** https://github.com/arjunkshah/diskit-831d

---

## Factory skills (reuse across projects)
# Loopy factory skills

Patterns that work across projects:

- Scaffold with README, tests, and a single clear entrypoint before features.
- Push all source files each turn — not just markdown logs.
- Prefer small, shippable increments mapped to Linear plan steps.
- When tests fail, fix the named test before adding features.
- Browser QA errors are blocking until resolved or explicitly waived.

---

## Project skills
# Project skills

Agent-maintained conventions for this repo (update as you learn):

- **Stack:** (fill on turn 1)
- **Test command:** `pytest` or `npm test`
- **Run command:** (fill when known)
- **Deploy:** (fill when known)

---

## Product brand (Nebius)
- **Product name:** Space Scout
- **Tagline:** Find wasted space
- **GitHub repo slug:** diskit
- Use this brand in README, CLI name, package metadata, and user-facing copy.

---

## Project tracking (Composio)
**Linear project:** https://linear.app/dihsign/project/disk-space-analyzer-9d336f416e06
**GitHub repo:** https://github.com/arjunkshah/diskit-831d

## GitHub & Composio (sponsor stack)
- **GitHub repo:** https://github.com/arjunkshah/diskit-831d
  - Commit and push all code each turn (`git add -A && commit && push`).
- **Linear project:** https://linear.app/dihsign/project/disk-space-analyzer-9d336f416e06

## Instructions
- Scaffold MVP. Include README + tests.
- Push all source code to GitHub — not just markdown.
- Make the project deployable on Vercel production. Include the required Vercel entrypoint/config.
- Nebius routes later turns — research will not repeat unless explicitly refreshed.

Build now.
