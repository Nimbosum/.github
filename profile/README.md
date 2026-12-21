# ![Nimbosum](logo.svg)

## Introduction: Concept for a next-generation cloud solution
The end goal of the Nimbosum project is to create an ecosystem with an Apple level of polish, but that's completely free, decentralized, and gives you full control of your data.

The name comes from the Latin word _nimbosum_, meaning fog. The cloud is just someone else's computer. By self-hosting Nimbosum, you are bringing the cloud to you, down to the ground; hence, fog!

## Problems with existing cloud solutions

There are a number of problems with existing cloud solutions that Nimbosum aims to address.

### The corporate solutions (Apple One, Google One, Microsoft 365, etc.)
These are used by most people, businesses, and other entities that need cloud services, likely out of convenience. They're trivial to set up, but require a subscription fee for all but the most basic of usage. By nature, they're highly proprietary and closed-source, especially Apple's. Despite the incomprehensible amount of funding being poured into them, they somehow manage to be buggier than most of the other solutions out there, especially Microsoft's offering.

### The off-the-shelf solutions (NASes made by Synology, QNAP, etc.)
Commercially available NASes, aka Network Attached Storage, come the closest to Nimbosum's main end goal of making it easy for anyone to take control of their data. However, most NASes on the market are locked down, with proprietary, closed-source software and hardware. While you own the hardware, you're far from having full control over it and the software. This is especially annoying because the software often feels clunky and outdated, and is missing features that would make it a true drop-in replacement for the corporate solutions for some people.

### The existing self-hosted solutions (Nextcloud, Immich, Jellyfin, etc.)
These, while free and open for the most part, have their own issues, which are further subdivided below.

#### Fragmentation
In my opinion, this is the number one issue with these solutions. While there is a self-hosted app for just about anything you might want, each app needs to be installed, configured, and updated separately. Maintaining these apps requires a significant amount of time and IT knowledge.

#### Jank
Unfortunately, many of these self-hosted solutions are not professional quality software, and it shows. Despite their occasional issues, the corporate and off-the-shelf solutions maintain a level of polish which most self-hosted solutions can't touch.

#### Lack of native apps
Making good native apps is hard. For desktop apps especially, most of these solutions resort to Electron wrappers of their web apps. This goes for all the solutions mentioned thus far.

Just as an example, [Nextcloud Memories](https://apps.nextcloud.com/apps/memories) is a very nice piece of software for viewing and editing photos. It appears to integrate well with Nextcloud. However, there is no iOS app, and the Android app is a work in progress.

## Design goals for Nimbosum

In order of priority.

### 1. Free in every sense
[This Wikipedia article](https://en.wikipedia.org/wiki/Wikipedia:Gratis_versus_libre) has details. In summary:
- _Gratis_: Free "as in beer": Free to download and use
- _Libre_: Free "as in speech": Free to copy, change, and improve as you see fit

### 2. Easy to use yet powerful
Apple philosophy. "It just works." One command to install; everything else happens through a GUI anyone can understand. Everything is thoroughly documented, with simple instructions for the layman as well as advanced instructions for the power user. The design and layout of every app will be modeled after existing commercial apps such as Google Drive and Slack, to minimize the learning curve.

### 3. Self-contained yet modular
One of the biggest problems with existing cloud solutions is the fragmentation. Nimbosum's architecture will be designed around (mostly) self-contained apps, but these apps will be hosted by a single server, and designed to work together. Only one app, Dash, will be required and installed by default. The rest are optional, so you can install what you need and nothing more.

### 4. Compatible
Nimbosum will make use of existing standards and protocols as much as possible, to allow for wide compatibility with existing email clients, calendars, chat programs, etc. For anything with less widespread support, all official Nimbosum apps will have native versions available for Windows, macOS, Linux, iOS, and Android.

### 5. Ultra fast
Most of Nimbosum's interface will be designed to work without JavaScript, to reduce loading times and make it snappy even on low-powered devices.

### 6. ✨ ａｅｓｔｈｅｔｉｃ ✨
Apps will have a polished, consistent interface across all platforms. Various customization options will be available, including a light/dark theme and theme color.

### 7. Minimal AI
Use of AI to generate any code or other assets is kept to a minimum. (For example, AI was not used at all in the creation of the README for this project, including the logo.) Anything AI-generated is reviewed thoroughly before use. **Fully AI-generated pull requests will not be accepted under any circumstances.**

## Potential tech stack
Subject to change.
- [Bun](https://bun.sh): Fast, modern JavaScript runtime. Also handles linting and formatting.
- [SvelteKit](https://svelte.dev/): A modern full-stack web framework that supports features like SSR (server-side rendering), enabling elegant development of snappy apps.
- [SQLite](https://sqlite.org/index.html): A lightweight database solution.
- [Drizzle](https://orm.drizzle.team/): Handles the connection between the database and SvelteKit.
- [Tailwind](https://tailwindcss.com/): Makes writing CSS a breeze (no pun intended).
- [Better Auth](https://better-auth.com/): Handles authentication without reinventing anything.

## Planned apps

### Dash
The core of Nimbosum. Handles the installation and setup of other apps, and shows information from all apps in one place in the form of widgets.

### Files
Replacement for the likes of [Dropbox](https://www.dropbox.com/) and [Google Drive](https://www.google.com/drive/). Supports backing up entire devices.

### Chat
[Matrix](https://matrix.org/) client and server rolled into one. Must be able to take the place of both [Discord](https://discord.com/) and [Slack](https://slack.com/).

### Docs, Sheets, and Slides
The standard office suite.

### Notes
A simple note-taking application.

### Email
An email client. Allows setting up email accounts using a built-in email server, as well as popular services like [Gmail](https://mail.google.com/mail).

### More apps
- Calendar
- Projects (Tasks/Kanban)
- Photos
- Videos
- Music
- Books
- News
- Weather
- Backup
- Passwords
- VPN
- External Site

## Roadmap
Development will start with a proof of concept built with the aforementioned potential tech stack. The Dash and Files apps, being the most important parts of the project, will be built first.

If the development and user experience remain consistently positive throughout the development of these two apps, development of the entire project will proceed using the same tech stack.

On the other hand, if notable issues are found, changes to the tech stack may be made to address these issues, which may include finding an entirely new stack that better suits the project's goals.
