To support TNO it requires several distributed environments and different types of architecture.
Within government there is the local office, on-premise infrastructure, and on-premise Openshift infrastructure.
Externally cloud based infrastructure is hosted within Azure and GitHub.

> The TNO solution environments have not yet been fully designed or implemented.

## Diagram

![Environments](assets/environments.png)

## Existing Office Infrastructure

The following diagram provides some insight into how the on location office is setup to support the capture of audio, video, and online data sources.

> Diagram details not yet complete

[![Office Infrastructure](assets/office-infrastructure.png)](assets/office-infrastructure.png)

All inputs to the NAS are through network connection. Kalel plays a significant role in all channel selections. Please check under `Kalel>File>Events` for text selection commands.

### CC Radio Plus tuner

- (channel selected at CC tuner)
- **Input** - AC & radio signals Output 3.5mm (F) to Linux PC Fedora 10 - _Delta 1010LT PCI card_

### Grace Digital tuners

- (channel selected at Grace tuner)
- **Input** - network connection & AC Output - two RCA (F) to Linux PC Fedora 10 - _Delta 1010LT PCI card_

### Hansard Vecima feed

- (channels are selected on the PC and in Kalel)
- **Input** - AC & coax cable feed from Legislature passing through numerous amps Output - coax (F) analogue Victoria Shaw television feed to multiple splitters to Linux PC Fedora 10 - _WinTV-HVR-1600 card_

### Shaw satellite boxes

- (channels selected at the Shaw tuner)
- **Input** - AC, satellite dish (roof 617 Gov't) - splitter - Shaw tuners Output - coax (F) to Linux PC Fedora 10 - _WinTV-HVR-1600 card_

### Shaw cable boxes

- (channels selected at the Shaw tuner)
- **Input** - AC, Shaw coax feed - Shaw tuners Output - coax (F) to Linux PC Fedora 10 - _WinTV-HVR-1600 card_

### Raspberry PI

- (channel selected at Shaw tuner)
- **Input** - network, AC & USB 2.0 Output - Network connection to NAS Connection
- note - HDMI output from Shaw tuner to HDMI splitter to HDMI to USB converter to USB input in Raspberry PI. (the HDMI splitter was inserted to overcome propriety restrictions)

The support budget for this equipment is included in the AKTIV support contract which includes application support, 24/7 on call support and all troubleshooting work. All of the current A/V capture solutions were created using off-the-shelf hardware. GDX is interested in bringing all the support for TNO in-house. As a result, we are looking for a more reliable, purpose built solution for all AV capturing. The current system requires daily on-site maintenance and would not meet the WFH requirement of the current upgrade.

Please note, many of these solutions are expiring. We had to move to Raspberry PI as the new WinTV cards and drivers had computability issues. Similarly, the Delta cards no longer work in the gov't PCs we can acquire.

## The Audio and Video Capture Process

Audio and Video streams are collected using a variety of devices but in each case the process follows these steps:

- The audio/video signal is received by a tuner or digital capture device.
- The capture device feeds a signal into an A/V card mounted in a Lenovo PC or Raspberry PI (running Linux).
- The A/V card maps to a device in the host operating system's /dev directory.
- Once per day Jorel spawns an ffmpeg **capture** process that streams the digital content from this device and stores it in a single NAS file.
- At intervals, defined in the Jorel event table, **clips** are extracted from the parent file and are stored on the NAS located in Victoria.
- The timespan of these clips overlap so that there is no missed content.
- As the clips are extracted based on the time of day, it is important that, should the capture event start late, the start time of recording is noted in the database. This then becomes the timestamp relative to which the clips are extracted.
- Relevant clips are imported into QuickTime by editors, where the overlapping sections and any unwanted content are removed.
- The curated clips are then saved to local storage on the editor's workstation.
- The editors use Kalel to upload the completed clips to the web-accessible storage in Kamloops and create a corresponding news item.
- At the end of the day a ShellCommand event runs that terminates the capture process.

### Capture server infrastructure

The Events table contains records describing 18 media servers that appear to be active. A media server can capture at most two television channels or six radio channels. Some servers support a mix of TV and radio capture, in which case at most one TV channel can be processed. The table below shows the channel assignments of the various servers:

| Server&nbsp;Process | Sources | Type |
|---------------------|-------|---------|
| media1 | CIVT, BNN | TV News |
| media2 | CBYK, CFAX, CKNW, CKFU, CBU_2, CJCN | Talk Radio |
| media3 | CKPG, CBUT | TV News |
| media4 | CFJC, CHAN | TV News |
| media5 | CHBC | TV News |
| media6 | CIVI, Global | TV News |
| media7 | CHECK, CTV | TV News |
| media8 | CJRJ, CHNM TV, CKSP, CKYE | TV News/Talk Radio |
| media9 | CHNL, CBYG, CBU, CBCV, CKFR, CKWX | Talk Radio |
| media10 | CHMB, CBTK, CJVB, CACA, NWTEST | Talk Radio |
| media11X | PTC | TV News |
| mediaHD2 | CFTV | TV News |
| mediaHD2X | ZeeTV | TV News |
| mediaHD3X | HDCHAN6 | TV News |
| mediaHDRasp1 | CBC Newsworld | TV News |
| mediaHDRasp2 | CBUT | TV News |
| mediaHDRasp3 | CKPG, APTN | TV News |

### Capture and clip commands 

The capture commands are run by Jorel either at 12:10 am or 3:00 am every day to start capturing a day’s worth of programming. The values in square brackets are substitution variables that are replaced with values from other fields in related database tables or files:

| CHMB&nbsp;Talk&nbsp;Radio ||
------------------|---------|
| Capture | ffmpeg -f oss -i /dev/[channel] -t [duration] -acodec mp2 -ab 64k -ar 22050 -vol 550 -y [capture] &> /dev/null |
| Clip | ffmpeg -ss [start] -i [capture] -t [duration] -f mov -acodec alac -ab 64k -ar 22050 -vol 550 -y [clip].mov &> /dev/null |

| Global&nbsp;TV&nbsp;News ||
------------------|---------|
| Capture | cat /dev/[channel] \| tee [capture] \| ffmpeg -i - -t [duration] -f mpeg -vcodec mpeg2video -b 1000k -s 360x240 -r 25 -acodec mp2 -ab 128k -y [streamlocal].mpg &> /dev/null |
| Clip | ffmpeg -ss [start] -i [streamlocal].mpg -t [duration] -f mov -vcodec mpeg4 -sameq -vsync 1 -acodec alac -ab 128k -async 22050 -vol 75 -y [clip].mov &> /dev/null |

Clip commands are also run by Jorel on a fixed schedule. The clip values are templates with substitution variables that are populated from the EVENT_CLIPS table. Clips run many times per day and slice the file being captured into usable chunks with explicit start and end times. Here are the clip records for CHMB and Global TV News:

### CHMB Talk Radio

<a href="assets/chmb-clips.jpg"><img src="assets/chmb-clips.jpg" width="750"></a>

### Global TV News

<a href="assets/global-clips.jpg"><img src="assets/global-clips.jpg" width="750"></a>
<a href="assets/global-clips2.jpg"><img src="assets/global-clips2.jpg" width="750"></a>
<a href="assets/global-clips3.jpg"><img src="assets/global-clips3.jpg" width="750"></a>

## AV Server Room inventory

Video and audio are captured using two different platforms (mouse hover provides an image description):

- Lenovo tower systems running Linux (analog).
- Raspberry PI systems running Linux (digital).

The row of tower systems below left represents the majority of the media boxes listed in the events table. The two Raspberry PI devices are mediaHDRasp3 (right) mediaHDRasp2 (left).

<a href="assets/lenovo-front.jpg"><img src="assets/lenovo-front.jpg" width="435" title="Row of Lenovo/Linux analog video capture boxes"></a>
<a href="assets/raspberry-pi.jpg"><img src="assets/raspberry-pi.jpg" width="435" title="Raspberry PI digital video capture boxes"></a>

The media boxes are arranged in ascending order, by name, from left to right. The image on the left includes media4, media5 and media6. These machines store the captured video on one of the 4 Terrabyte storage devices on the right (local NAS). The other NAS is spare and has been configured for use as a mapped drive for testing from home office locations.

<a href="assets/lenovo-face-on.jpg"><img src="assets/lenovo-face-on.jpg" width="435" title="Media capture boxes media4, media5 and media6"></a>
<a href="assets/nas-front.jpg"><img src="assets/nas-front.jpg" width="435" title="Raspberry PI digital video capture boxes"></a>

Audio and Video signals enter the server room by different routes. The digital radio tuners received their input directly from RJ45/Cat8 Ethernet cables. The Motorolla DSR600 satellite tuners get their input from a satellite dish on the roof.

<a href="assets/hd-boxes-front.jpg"><img src="assets/hd-boxes-front.jpg" width="290" title="Front of satellite TV boxes"></a>
<a href="assets/hd-boxes.jpg"><img src="assets/hd-boxes.jpg" width="290" title="Rear of satellite TV boxes (closeup)"></a>
<a href="assets/radio-boxes-front.jpg"><img src="assets/radio-boxes-front.jpg" width="290" title="Front of digital radio tuners"></a>

There are two types of radio tuner. On the left is the Grace Tuner rear and on the right is the CC Radio Tuner rear. The CC Radio Tuner is newer, smaller, more reliable and more capable.

<a href="assets/old-tuner-back.jpg"><img src="assets/old-tuner-back.jpg" width="435" title="Grace Tuner rear"></a>
<a href="assets/new-tuner-back.jpg"><img src="assets/new-tuner-back.jpg" width="435" title="CC Radio Tuner rear"></a>

The Lenovo towers ingest analog audio and video using the expansion card models identified under "Existing office infrastructure" above. Each tower can capture from at most two analog TV feeds using separate expansion cards. This limit is based on previous reliability and longevity research performed by Aktiv Solutions. The ingestion of analog audio puts less stress on the hardware so multiple (currently at most six) audio feeds can be captured by a single tower. The images below illustrate the interface types and arrangements for these two cases. Media10 is shown on the left, media4 is on the right.

<a href="assets/audio-capture-back.jpg"><img src="assets/audio-capture-back.jpg" width="435" title="Analog audio capture (media10) "></a>
<a href="assets/video-capture-back.jpg"><img src="assets/video-capture-back.jpg" width="435" title="Analog video capture (media4)"></a>

One of the towers (media8) captures both video and audio concurrently. 

<a href="assets/av-capture-back.jpg"><img src="assets/av-capture-back.jpg" width="870" title="Analog video and audio capture (media8)"></a>

Digital video is captured using the Raspberry PI devices. As these share the form factor of a credit card there is no room internally for expansion hardware. For this reason separate HDMI capture cards are required for each channel (below left). An interstitial device (splitter) is also required between the HDMI source and the capture card (below right).

<a href="assets/pi-capture-cards.jpg"><img src="assets/pi-capture-cards.jpg" width="435" title="Rapberry PI capture cards"></a>
<a href="assets/production-splitter.jpg"><img src="assets/production-splitter.jpg" width="435" title="Digital video splitter"></a>

Prior to adopting the Raspberry PI as the digital video capture device, three additional Lenovo towers were purchased and configured for this purpose. These have more CPU and more memory than the other media boxes, but they were never able to reliably accomplish the task. They are currently being used for purposes other than video ingestion, including Jorel2 testing. 

The Raspberry PI devices proved to be much more capable at capturing digital video, likely because they store the video stream on their local solid-state drives. The three proposed HD capture servers are shown below.

<a href="assets/hd-boxes-back.jpg"><img src="assets/hd-boxes-back.jpg" width="870" title="Proposed HD video capture boxes"></a>

When a combination of hardware that adequately performs a task is identified, TNO will purchase multiple instances of those devices for future use. This mitigates the situation where newer models become incompatible over time. Two types of surplus hardware are shown below (Raspberry PIs and an HD video splitter).

<a href="assets/spare-raspberry.jpg"><img src="assets/spare-raspberry.jpg" width="435" title="Surplus Raspberry PI devices"></a>
<a href="assets/spare-hd-splitter.jpg"><img src="assets/spare-hd-splitter.jpg" width="435" title="Surplus digital video splitter"></a>
