This is a reference hub and showcase for how I run, secure, and document my homelab and daily Linux workflows as well as solutions for problems I have faced (see troubleshooting section).

## Hardware Stack

### Synology DS224+

I had a DS218j since around 2019, but in 2024 I finally upgraded to the [DS224+](https://www.synology.com/en-us/products/DS224+). I did so not only because of the better CPU but also because it can be upgraded with more RAM (it now has 2+4GB) which enables me also to run docker containers and VMs. I'm not sure if I'll keep it as my main server though once I have my proxmox server set-up. If it's the latter it will be used for offsite backups.

Configured Memory & Storage:

- 4GB SODIMM RAM
- Seagate IronWolf 4TB HDD
- [SanDisk Ultra 1TB SSD](https://www.amazon.de/dp/B0B7VM4SRX) - to be upgraded to a 4TB SSD once I can afford it

### Gaming PC

![Alt-Text](images/pc.jpg)

#### Case

In 2025 I built my first PC ever from the ground up. Normally I am not a big fan of desktop PCs because they tend to take up much space, but I wanted something that I can expand in the future. At first I was looking for some kind of tower case with lots of bays like the [THERMALTAKE Level 10 GT](https://www.newegg.com/thermaltake-atx-full-tower-level-10-series-secc-computer-case-black-level-10-gt/p/N82E16811133188). But again my taste is too exotic, so I settled for the [Newway NW1](https://www.amazon.de/dp/B0DMFSHX25?amp=). Then in august 2025 I changed my mind again and wanted a smaller case, because I bought an old used Chieftec case I could expand with lots of HDDs and optical drives. I googled for weird and uncommon cases with unique features and immediately fell in love with the first result: the [Jonsbo D31 mesh with screen](https://www.jonsbo.com/en/products/D31meshfupingbanBlack.html).

For now I am really happy with this case. The builtin screen is perfect for docking messengers or monitoring software or as a backup if my primary monitors aren't working. Currently I have it configured to display btop as a wallpaper (via a KDE plugin).

#### CPU

[AMD Ryzen 5 5600G - 6x 3.90 GHz AM4](https://www.mtimpex.com/de/amd-ryzen-5-5600g-am4.html)

#### GPU

For the GPU I went with the [ASUS Dual Radeon RX 7600 EVO OC Edition 8GB GDDR6](https://www.asus.com/motherboards-components/graphics-cards/dual/dual-rx7600-o8g-evo/) which seemed like a decent middle tier graphics card. It runs even Silent Hill 2 remake pretty well on higher details. As long as you play on Linux of course. On windows the performance was expectedly much worse. It runs smaller LLMs, though not well. For the future I'm planning on getting a GPU with decent vRAM (16GB upwards) to really get good use out of local models.

#### Other components

- Motherboard: [ASUS TUF Gaming B550M-PLUS WiFi II](https://www.amazon.de/dp/B09LMQ3ZW8)
- RAM: [Patriot Memory Viper Elite II DDR4 2x32GB](https://amzn.eu/d/12aOWg2)
- PSU: [Toughpower Gt](https://www.otto.de/p/thermaltake-thermaltake-toughpower-gt-750w-pc-netzteil-1x-pc-netzteil-80-plus-gold-C1960426002/)
- CPU cooler: [Thermalright Assassin X 120R Digital Black](https://amzn.eu/d/0xxMnzY)
- Rear fan: [Thermalright TL-S12](https://www.amazon.de/dp/B0C4T6Y3CN?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1)
- [USB PCIe 5 slot expansion card with power delivery](https://amzn.eu/d/duJcDAK)

#### Upgrade plans PC

- more powerful GPU for better LLM inference and maybe gaming with raytracing
- Top fans, maybe AIO cooler
- CPU with more powerful iGPU

### Raspberry Pi

![Alt-Text](images/rpi.jpg)

I have two RPis: a Raspberry Pi 3 which is currently not in use and a Raspberry Pi 4b 4GB which I currently use as an Arch-Linux server. I'm always having trouble finding good use cases, since I can do most stuff with my NAS already. I tried using it as a retro gaming station, but I hardly used it. So for now I have configured it as a server to experiment. I have WiFi antenna with monitor mode plugged in so I can practice a bit of pentesting. It also runs a [snowflake proxy](https://snowflake.torproject.org/ "I highly recommend installing it in every browser possible. Censorship is getting out of hand at the moment!").

Case is the awesome [GeeekPi Argon One V2](https://amzn.eu/d/1akkjzY) with [M.2 expansion](https://amzn.eu/d/biM5yOl) and an 250GB intenso SSD.

# Proxmox Server

Currently in planning. As mentioned earlier, I've bought a big chieftec tower with many slots and bays. The main idea behind a big tower-server was to be able to put all my old HDDs I have laying around to use. I will set it up as a media ripping station to finally populate my jellyfin library. Maybe I'll install a windows server instance too. What I also wanted to do is setting up a hardware firewall with wazuh or something similar. Though I am not sure if a small Lenovo ThinClient isn't better for that because of power consumption. To be honest, I'm not quite sure yet what I want to do with this server.

## Components

- [MSI B550-A PRO (AMD AM4, DDR4, M.2, USB 3.2 Gen 2, HDMI, ATX Motherboard)](https://amzn.eu/d/a7mh4LY)
- [Mars Gaming MPIII550P, ATX-PSU 550W](https://amzn.eu/d/bC9BsUe)
- [TR Assassin Spirit 120 EVO Black, 120mm PWM Quiet Fan](https://amzn.eu/d/5GSal1r)
- misc. old 2.5" HDDs with various capacities

# Laptop

Lenovo Thinkpad T570. Coming soon.

# Smartphone

Pixel 8 with GrapheneOS.

# Tablet

Pixel Tablet with GrapheneOS. Tried to use it as a laptop replacement. Not really useful for that, since it's media tablet with limited RAM and GrapheneOS and smart launcher seem to eat a lot of RAM.

# Router

Fritzbox 7590 AX from my ISP. Will upgrade to one with OpenWRT support once I can afford it.

# Misc. stuff & gadgets

- [2in1 LightBar](https://www.amazon.de/dp/B0B9HKRYWX) from 4smarts - Webcam and monitor lamp combined
- [Cherry secure board 1.0](https://www.cherry.de/de-de/produkt/secure-board-1-0) - haven't figured out how to configure the certificate for keylogger blocking, but I love the card reader

# Software Stack

## Hosted services

This is a list of services I host at the moment:

| Status | Service                                                     | Type | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Host   | Exposure |
| ------ | ----------------------------------------------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- |
| ✅     | **[CalibreWeb](https://lib.olips.cloud/login?next=%2F)** | 🐳   | E-book library.<br />Uses the calibre library on the NAS as backend, so I can maintain it via the desktop app but also have a nice web interface to share with others.                                                                                                                                                                                                                                                                                                                                                                                                          | NAS/PC | 🌐       |
| ✅     | **DigiKam**                                           | 📦   | Photo management application running on desktop PC.<br />Photos are stored on the NAS. I use the MariaDB on the NAS for more persistent and portable storage.                                                                                                                                                                                                                                                                                                                                                                                                                  | PC/NAS | 🔒       |
| ✅     | **Gitea**                                             | 📦   | Lightweight Git service for self-hosted repositories.<br />I like to mirror repos there that run the risk of being censored, like VPN and encryption protocols.                                                                                                                                                                                                                                                                                                                                                                                                                 | NAS    | 🌐       |
| ❌     | **[Glance](https://dash.olips.cloud)**                   | 🐳   | Personal dashboard.<br />Has currently a broken yaml config, so offline for now.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | NAS    | 🌐       |
| ✅     | **Gramps**                                            | 🐳   | Genealogy software.<br />Didn't want to be too reliant on MyHeritage, but also wanted the ability to access the family tree from anywhere.<br />Since the desktop app has an extension for websync, I can use both.                                                                                                                                                                                                                                                                                                                                                             | NAS    | 🔒       |
| ❌     | **Home Assistant Core**                               | 📦   | Home automation and IoT control platform. Don't have the hardware or the need to make use of it at the moment, but will in the future.<br />I'm especially interested in sensor readings, power consumption metrics and security cam feeds.                                                                                                                                                                                                                                                                                                                                     | NAS    | 🔒       |
| ✅     | **Jellyfin**                                          | 📦   | Free media system for streaming music, movies, and TV shows.<br />Currently rather empty library, at least in regards to actual movies and shows.<br />As soon as I have a big SSD and my Proxmox ripping station up and running, I will rip my whole bluray collection though.<br />I also have a plugin for ebooks installed. So I have all kinds of media in one app, which is very cool.                                                                                                                                                                                    | NAS    | 🌐       |
| ✅     | **MariaDB 10**                                        | 📦   | Open-source relational database server                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | NAS    | 🔒       |
| ❌     | **OpenObserve**                                       | 🐳   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | NAS    | 🔒       |
| ✅     | **OpenWebUI/Ollama**                                  | 🐳   | AI chat interface with local and remote LLMs.<br />Very nice to finally have central gateway/interface to use all my LLM providers with.<br />Had a problem getting answers from the models in the beginning, but that's resolved now. See [Issue #2](https://github.com/TuxLux40/TL40-Dots/issues/2).                                                                                                                                                                                                                                                                            | NAS    | 🌐       |
| ✅     | **Portainer**                                         | 🐳   | Docker management UI.<br />I have a free business license, which means I can use GitHub as SSO. Haven't gotten it to work yet though.                                                                                                                                                                                                                                                                                                                                                                                                                                           | NAS    | 🌐       |
| ✅     | **portainer-agent**                                   | 🐳   | Portainer agent for remote host management. Connected to portainer instance on the NAS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Raspi  | 🔒       |
| ✅     | **[Readeck](https://readeck.org/en/)**                   | 🐳   | Web content clipper.<br />Just found this recently. Very useful app to save webpages. It even converts them to epubs! And it has an Android app, which I always appreciate.                                                                                                                                                                                                                                                                                                                                                                                                     | NAS    | 🌐       |
| ✅     | **[snowflake-proxy](https://snowflake.torproject.org/)** | 🐳   | Donates bandwidth and helps Tor users circumvent censorship.<br />Highly recommend to install the browser extension wherever possible.                                                                                                                                                                                                                                                                                                                                                                                                                                          | Raspi  | n.A.     |
| ✅     | **SSO Server**                                        | 📦   | Single Sign-On server for unified authentication                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | NAS    | 🌐       |
| ✅     | **Synology Directory Server**                         | 📦   | LDAP/Active Directory service for centralized user management.<br />Rather overkill for me as a single person, but I was hoping to connect it to different services I host so I don't have to create credentials for every new service.<br />But it's much easier and faster to do the latter, so I am not really using it at the moment.                                                                                                                                                                                                                                       | NAS    | 🌐       |
| ✅     | **Synology Drive**                                    | 📦   | Cloud storage and synchronization service.<br />Love it. Use it for all my documents and as a central sync hub, e.g. for the download folders of different devices.                                                                                                                                                                                                                                                                                                                                                                                                             | NAS    | 🌐       |
| ✅     | **Synology Photos**                                   | 📦   | Photo management and sharing application.<br />Features are meh, but at least it's private.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | NAS    | 🌐       |
| ❌     | **Vaultwarden**                                       | 🐳   | Password manager - currently unused.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | NAS    | 🌐       |
| ✅     | **WebDAV Calendar & Contacts**                        | 📦   | CalDAV/CardDAV service for calendar and contact synchronization.<br />The webapps themselves are decent, but somehow I always have problems with syncing. Be it missing contacts, unreachable server, pixelated contact photos or mangled formats.<br />I will probably replace it with NextCloud or Baikal at some point.<br />For contacts at least I would also like to use Protonmail, if their app would integrate into Androids contact storage.<br />For calendar though I'm reliant on CalDAV due to the integration into widgets and launchers on Linux and Android. | NAS    | 🌐       |

### Legend

| Symbol | Meaning                      |
| ------ | ---------------------------- |
| ✅     | Currently in use and running |
| ❌     | Not in use                   |
| 🐳     | Docker container             |
| 📦     | Local package/service        |
| 💻     | Desktop application          |
| NAS    | Network Attached Storage     |
| PC     | Desktop PC                   |
| Raspi  | Raspberry Pi                 |
| 🌐     | Publicly accessible          |
| 🔒     | Private/locally accessible   |
