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
https://github.com/byron/dua-cli
`i`
`interactive`
`?`

Please note that great care has been taken to prevent accidental deletions due to a multi-stage
process, which makes this mode viable for exploration.

The help screen can be localized via the standard POSIX locale environment variables, in the
usual order of precedence `LC_ALL` > `LC_MESSAGES` > `LANG`. English is the default; currently
Japanese (`ja`) is also available when the locale uses UTF-8 or omits the codeset:

`LC_ALL`
`LC_MESSAGES`
`LANG`
`ja`

### Configuration

`dua` can read an optional configuration file from your OS-specific config directory:

`dua`
`$XDG_CONFIG_HOME/dua-cli/config.toml`
`~/Library/Application Support/dua-cli/config.toml`
`%APPDATA%\dua-cli\config.toml`

If the file is missing, defaults are used.

Currently supported options: [...] `cargo`

For Unix…

`cargo install dua-cli
# And if you don't need a terminal user interface (most compatible)
cargo install dua-cli --no-default-features
# Compiles on most platforms, with terminal user interface
cargo install dua-cli --no-default-features --features tui-crossplatform`

For Windows, nightly features are currently required.

`cargo +nightly install dua-cli`

#### VoidLinux

Via `xbp

### [4] Tracking down where disk space has gone on Linux?
https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux
The output of the "ncdu" program. The output is listing files in /usr/portage/distfiles in descending size order, with the file size and name. The user is in the middle of deleting the 239.1 MiB "firefox-57.0.source.tar.xz" file, as it is superceded by the 239.4 MiB "firefox-57.0.1.source.tar.xz" later version.
Mithical's user avatar
`sudo apt install ncdu`
`ncdu -x`
`sudo ncdu -rx /`
`-r`
`-x`

Don't go straight to `du /`. Use `df` to find the partition that's hurting you, and then try `du` commands.

`du /`
`df`
`du`

One I like to try is

`# U.S.
du -h <dir> | grep '[0-9\.]\+G'
# Others
du -h <dir> | grep '[0-9\,]\+G'` [...] Stephen Kitt's user avatar

## 40 Answers 40

Try `ncdu`, an excellent command-line disk usage analyser:

`ncdu`

The output of the "ncdu" program. The output is listing files in /usr/portage/distfiles in descending size order, with the file size and name. The user is in the middle of deleting the 239.1 MiB "firefox-57.0.source.tar.xz" file, as it is superceded by the 239.4 MiB "firefox-57.0.1.source.tar.xz" later version. [...] (FileLight and KDirStat are ideal for GUI.)

Jeff Schaller's user avatar
hometoast's user avatar
`du`
`ncdu`
`ncdu`
`gdu`
`dua-cli`

### [5] My Favorite Command Line Tools - dalanmiller
https://blog.dalanmiller.com/my-favorite-command-line-tools
`cat` is one of the most useful tools of the command line and `bat` just brings it into the modern era with syntax higlighting and some other neat tidbits. Just alias `cat` to `bat` and don't look back. My only recommendation would be to make line numbers not present by default!

# `dua`

GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast.

View disk space usage and delete unwanted data, fast. - GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast.

GitHubByron [...] Very useful tool for drilling into what is taking up space. I used DaisyDisk for an annoyingly long time longing for the same experience as WinDirStat on Mac. `ncdu` has become my main tool for figuring out space issues or unexpected directory growth on any of my machines.

# `restic`

GitHub - restic/restic: Fast, secure, efficient backup program

Fast, secure, efficient backup program. Contribute to restic/restic development by creating an account on GitHub.

GitHubrestic

> restic is a backup program that is fast, efficient and secure.

I have two datasets that would be horrible to lose:

1. A lifelong repository of pictures
2. A lifelong repository of documents of a

### [6] GitHub - toolleeo/awesome-cli-apps-in-a-csv
https://github.com/toolleeo/awesome-cli-apps-in-a-csv
duf - Disk Usage/Free Utility.
   Dust - du + rust = dust. Like du but more intuitive.
   dutree - A tool to analyze file system usage written in Rust.
   erdtree - A multithreaded file-tree visualizer and disk usage analyzer.
   gdu - Pretty fast disk usage analyzer written in Go. Gdu is intended primarily for SSD disks where it can fully utilize parallel processing. However, HDDs work as well, but the performance gain is not so huge.
   mac-storage-manager - A cross‑platform CLI for macOS & Linux that reclaims disk space by identifying and removing large apps and associated files, with multi‑language interface (40+ translations), robust logging, and seamless Homebrew integration (macOS) for a safe, interactive cleanup experience. [...] ##  - a Perl script that calls `du` and displays a pretty histogram with optional colors allowing to immediately see the directories which take most disk space.
   dfc - Report file system space usage information with style.
   diskonaut - Terminal disk space navigator that traverse the file-system with a TUI interface.
   diskroaster - Multi-threaded disk testing utility that writes and verifies data on a raw disk device (designed to stress-test h

### [7] Beautifying your programs
https://medium.com/@Totally_Not_A_Haxxer/beautifying-your-programs-edbd26439e8a
- [x] 

Remember me for faster sign in

 

> Summary

There are many ways to style CLI’s ( Command Line Interface ) based applications, however it all depends on your program. While the flow of logical processing and understanding will not change the understanding and design will. This is just a unique way to make your tools or frameworks nicer, you do not always need a nice beautiful banner but it really does build real world experience when in the future you may need to build TUI based applications or even GUI’s like the one below.

Image 12

UX

Design

Programming

Tech

Development



1189

[](

[](

Image 32: The 5-Minute Mental Reset That Actually Works

Image 33: Age of Awareness

In

Age of Awareness

by

Sam Liberty

·

Dec 10, 2025 [...] like the ascii banner in caster. Here are a few things that can make your banners more modern. [...] # Beautifying your programs. This article talks about understanding… | by Totally_Not_A_Haxxer | Medium

Sitemap

Open in app

Sign up

Sign in

 based applications ONLY, the logic flow of design will fall for anything but as far as colors, hexes and repositories / tools go it will be for only CLI based applications. Ofc you can fit ASCII

### [8] Visualize Your Disk Space Usage with WinDirStat - YouTube
https://www.youtube.com/watch?v=TRFDaO3DmTo
that, it highlights with a white box all of them so I can then click and see what they are, like 
here's a Windows Server data center DVD, etc. So you can delete files that you know for 
certain you don't need that you created. I highly recommend not deleting operating 
system files because that can cause your system not to work properly. So as you can 
see, you can quickly get your space back on your computer and just at a glance know 
what's hogging all the space. Hopefully, this program will let you get back lots of room on 
your computer quick. And if you like this video, please give the video a like 
and subscribe to my channel, and I plan on making more in the future. 
Thank you so much, and have an awesome day!  :) [...] 27 comments
### Transcript:
I'm going to show you the fastest way that I 
know of to find and delete really large files on your hard drive that you might not even need. 
It's quite simple. Open a web browser like Google Chrome, and in the address bar at the very top, 
type 'windirstat.net' and push Enter. You should reach a web page that looks like this. Click 
on the 'permanent links' on the left column, and then underneath 'current installer,' click on 
th

---

## Firecrawl deep research (via Composio)

### shell - Generate disk usage graphs/charts with CLI only tools in Linux - Stack Overflow
New: Stack Overflow For Agents. The next generation of knowledge exchange.
[Learn more](https://agents.stackoverflow.com/?utm_medium=product&utm_source=stackoverflow-community&utm_campaign=sofa-launch)

[dismiss](https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux# "dismiss")

##### Collectives™ on Stack Overflow

Find centralized, trusted content and collaborate around the technologies you use most.

[Learn more about Collectives](https://stackoverflow.com/collectives)

**Stack Internal**

Knowledge at work

Bring the best of human thought and AI automation together at your work.

[Explore Stack Internal](https://stackoverflow.co/internal/?utm_medium=referral&utm_source=stackoverflow-community&utm_campaign=side-bar&utm_content=explore-teams-compact-popover)

# [Generate disk usage graphs/charts with CLI only tools in Linux](https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux)

[Ask Question](https://stackoverflow.com/questions/ask)

Asked17 years, 9 months ago

Modified [8 years, 3 months ago](https://stackoverflow.com/questions/40737/generate-disk-usage-graphs-charts-with-cli-only-tools-in-linux?lastactivity "2018-03-21 06:06:39Z")

Viewed
17k times


This question shows research effort; it is useful and clear

11

This question does not show any research effort; it is unclear or not useful

Save this question.

[Timeline](https://stackoverflow.com/posts/40737/timeline)

Show activity on this post.

[In this question](https://stackoverflow.com/questions/32230/tracking-down-where-disk-space-has-gone-on-linux) someone asked for ways to display disk usage in Linux. I'd like to take this one step further down the cli-path... how about a shell script that takes the output from something like a reasonable answer to the previous question and generates a graph/chart from it (output in a png file or something)? This may be a bit too much code to ask for in a regular question, but my guess is that someone already has a oneliner laying around somewhere...

- [linux](https://stackoverflow.com/questions/tagged/linux "show questions tagged 'linux'")
- [shell](https://stackoverflow.com/questions/tagged/shell "show questions tagged 'shell'")
- [storage](https://stackoverflow.com/questions/tagged/storage "show questions tagged 'storage'")
- [diskspace](https://stackoverflow.com/questions/tagged/diskspace "show questions tagged 'diskspace'")
- [disk](https://stackover

### gnome - Is there any software for visual display of disk space? - Ask Ubuntu
- [Ubuntu](http://www.ubuntu.com/)
- [Community](http://community.ubuntu.com/)
- [Ask!](http://askubuntu.com/)
- [Developer](http://developer.ubuntu.com/)
- [Design](http://design.ubuntu.com/)
- [Hardware](http://www.ubuntu.com/certification)
- [Insights](http://insights.ubuntu.com/)
- [Juju](https://jujucharms.com/)
- [Shop](http://shop.ubuntu.com/)
- [More ›](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space#)
  - [Apps](http://apps.ubuntu.com/)
  - [Help](https://help.ubuntu.com/)
  - [Forum](http://ubuntuforums.org/)
  - [Launchpad](http://www.launchpad.net/)
  - [MAAS](http://maas.ubuntu.com/)
  - [Canonical](http://www.canonical.com/)

New: Stack Overflow For Agents. The next generation of knowledge exchange.
[Learn more](https://agents.stackoverflow.com/?utm_medium=product&utm_source=stackoverflow-community&utm_campaign=sofa-launch).


[dismiss](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space# "dismiss")

**Stack Internal**

Knowledge at work

Bring the best of human thought and AI automation together at your work.

[Explore Stack Internal](https://stackoverflow.co/internal/?utm_medium=referral&utm_source=askubuntu-community&utm_campaign=side-bar&utm_content=explore-teams-compact-popover)

# [Is there any software for visual display of disk space?](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space)

[Ask Question](https://askubuntu.com/questions/ask)

Asked10 years, 9 months ago

Modified [10 months ago](https://askubuntu.com/questions/670893/is-there-any-software-for-visual-display-of-disk-space?lastactivity "2025-08-05 16:04:25Z")

Viewed
69k times


This question shows research effort; it is useful and clear

34

This question does not show any research effort; it is unclear or not useful

Save this question.

[Timeline](https://askubuntu.com/posts/670893/timeline)

Show activity on this post.

I'm looking for an application which allows me to see what is consuming the most disk space and also _to delete the files_ from there.

- [gnome](https://askubuntu.com/questions/tagged/gnome "show questions tagged 'gnome'")
- [software-recommendation](https://askubuntu.com/questions/tagged/software-recommendation "show questions tagged 'software-recommendation'")

[Share](https://askubuntu.com/q/670893)

Share a link to this question

Copy link [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/ "The current licen

### GitHub - Byron/dua-cli: View disk space usage and delete unwanted data, fast. · GitHub
[Skip to content](https://github.com/byron/dua-cli#start-of-content)

You signed in with another tab or window. [Reload](https://github.com/byron/dua-cli) to refresh your session.You signed out in another tab or window. [Reload](https://github.com/byron/dua-cli) to refresh your session.You switched accounts on another tab or window. [Reload](https://github.com/byron/dua-cli) to refresh your session.Dismiss alert

{{ message }}

[Byron](https://github.com/Byron)/ **[dua-cli](https://github.com/Byron/dua-cli)** Public

- [Notifications](https://github.com/login?return_to=%2FByron%2Fdua-cli) You must be signed in to change notification settings
- [Fork\\
155](https://github.com/login?return_to=%2FByron%2Fdua-cli)
- [Star\\
6k](https://github.com/login?return_to=%2FByron%2Fdua-cli)


main

[**17** Branches](https://github.com/Byron/dua-cli/branches) [**131** Tags](https://github.com/Byron/dua-cli/tags)

[Go to Branches page](https://github.com/Byron/dua-cli/branches)[Go to Tags page](https://github.com/Byron/dua-cli/tags)

Go to file

Code

Open more actions menu

## Folders and files

| Name | Name | Last commit message | Last commit date |
| --- | --- | --- | --- |
| ## Latest commit<br>[![Byron](https://avatars.githubusercontent.com/u/63622?v=4&size=40)](https://github.com/Byron)[Byron](https://github.com/Byron/dua-cli/commits?author=Byron)<br>[Release dua-cli v2.37.0](https://github.com/Byron/dua-cli/commit/41a21e6f36ba69357b836b48a81ee5e60ce95c4e)<br>failure<br>14 hours agoJun 21, 2026<br>[41a21e6](https://github.com/Byron/dua-cli/commit/41a21e6f36ba69357b836b48a81ee5e60ce95c4e) · 14 hours agoJun 21, 2026<br>## History<br>[1,113 Commits](https://github.com/Byron/dua-cli/commits/main/) <br>Open commit details<br>[View commit history for this file.](https://github.com/Byron/dua-cli/commits/main/) 1,113 Commits |
| [.github](https://github.com/Byron/dua-cli/tree/main/.github ".github") | [.github](https://github.com/Byron/dua-cli/tree/main/.github ".github") | [See if the windows-2022 image will work for us.](https://github.com/Byron/dua-cli/commit/7abf86a7c214452425bacb8290b0436119f795da "See if the windows-2022 image will work for us.") | 11 months agoAug 2, 2025 |
| [ci](https://github.com/Byron/dua-cli/tree/main/ci "ci") | [ci](https://github.com/Byron/dua-cli/tree/main/ci "ci") | [fix: respect CARGO\_HOME in install script](https://github.com/Byron/dua-cli/commit/ea756c61828ac13e13853d84747dfef5a82d7a48 "fix: respect CARGO_HOME in install script") | 3 w

### command line - Tracking down where disk space has gone on Linux? - Unix & Linux Stack Exchange
New: Stack Overflow For Agents. The next generation of knowledge exchange.
[Learn more](https://agents.stackoverflow.com/?utm_medium=product&utm_source=stackoverflow-community&utm_campaign=sofa-launch).


[dismiss](https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux# "dismiss")

**Stack Internal**

Knowledge at work

Bring the best of human thought and AI automation together at your work.

[Explore Stack Internal](https://stackoverflow.co/internal/?utm_medium=referral&utm_source=unix-community&utm_campaign=side-bar&utm_content=explore-teams-compact-popover)

# [Tracking down where disk space has gone on Linux?](https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux)

[Ask Question](https://unix.stackexchange.com/questions/ask)

Asked17 years, 10 months ago

Modified [3 years, 1 month ago](https://unix.stackexchange.com/questions/125429/tracking-down-where-disk-space-has-gone-on-linux?lastactivity "2023-05-12 14:43:58Z")

Viewed
1.1m times


This question shows research effort; it is useful and clear

836

This question does not show any research effort; it is unclear or not useful

Save this question.

[Timeline](https://unix.stackexchange.com/posts/125429/timeline)

Show activity on this post.

When administering Linux systems I often find myself struggling to track down the culprit after a partition goes full. I normally use `du / | sort -nr` but on a large filesystem this takes a long time before any results are returned.

Also, this is usually successful in highlighting the worst offender but I've often found myself resorting to `du` without the `sort`
in more subtle cases and then had to trawl through the output.

I'd prefer a command line solution which relies on standard Linux commands since I have to administer quite a few systems and installing new software is a hassle (especially when out of disk space!)

- [command-line](https://unix.stackexchange.com/questions/tagged/command-line "show questions tagged 'command-line'")
- [partition](https://unix.stackexchange.com/questions/tagged/partition "show questions tagged 'partition'")
- [disk-usage](https://unix.stackexchange.com/questions/tagged/disk-usage "show questions tagged 'disk-usage'")
- [command](https://unix.stackexchange.com/questions/tagged/command "show questions tagged 'command'")

[Share](https://unix.stackexchange.com/q/125429)

Share a link to this question

Copy link [CC BY-SA 2.5](https://creativec

### My Favorite Command Line Tools
![My Favorite Command Line Tools](https://blog.dalanmiller.com/content/images/2021/08/giphy-2.gif)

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