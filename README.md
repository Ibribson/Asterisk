# Note: This work was done in French.
# Note : Ce travail a été réalisé en français.
# Implementation of a Complete IP Telephony System with Asterisk on Ubuntu

## Technical Report

**Topic:** Setting up a complete IP telephony system with Asterisk  
**Author:** Ibrahima Ndaw  
**Supervisor:** Mr BA  
**Class:** LRSI 3

---

## Table of Contents
1. [Introduction](#introduction)
2. [Introduction to Asterisk](#introduction-to-asterisk)
3. [Installing Asterisk on Ubuntu (in a Virtual Machine)](#installing-asterisk-on-ubuntu-in-a-virtual-machine)
4. [Basic Configuration](#basic-configuration)
5. [Technical Analysis of Calls](#technical-analysis-of-calls)
6. [Advanced Telephone Services](#advanced-telephone-services)
7. [Coupling of Services](#coupling-of-services)
8. [Useful Commands and Diagnostics](#useful-commands-and-diagnostics)
9. [Tests](#tests)
10. [Conclusion](#conclusion)
11. [Appendices](#appendices)

---

## Introduction
The deployment of an IP telephony system (ToIP) is based on recent technologies that offer great flexibility and reduced cost compared to traditional telephony. This project sets up a complete environment based on the free software Asterisk, allowing management of audio calls, video, voicemail, transfers, queues, IVRs, conferences, and more. The report provides a step-by-step breakdown of system installation, configuration, and analysis, integrating tools such as Wireshark for monitoring and Google TTS for IVR.

---

## Introduction to Asterisk
Asterisk is an open source communication platform for building telephony applications. It allows VoIP call management, messaging, conferencing, IVR, and more.

**Main features:**
- VoIP (audio/video) calls
- Extensions and numbering plans
- Call Center (Queue)
- Multi-user conferencing
- Call forwarding
- Voice services (messaging, announcements)

---

## Installing Asterisk on Ubuntu (in a Virtual Machine)
> **Note:** All installation and configuration steps were performed inside a virtual machine running Ubuntu.

### Download and Prerequisites
- Update the system and install dependencies: `wget`, `build-essential`, `libxml2-dev`, etc.
- Download the latest stable version of Asterisk:
  ```sh
  wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-XX.tar.gz
  tar -xvzf asterisk-XX.tar.gz -C /var/lib/
  cd /var/lib/asterisk/scripts
  sudo ./install_prereq install
  sudo ./get_mp3_source.sh
  ```

### Compilation and Installation
- Configure and compile:
  ```sh
  cd /var/lib/asterisk
  sudo ./configure
  make
  make install
  make samples
  make config
  ```
- This installs binaries, sample configs, and sets up Asterisk as a service.

---

## Basic Configuration
### Configuring PJSIP Users
- Edit `/etc/asterisk/pjsip.conf` to define transports, endpoints, authentication, and registration.
- Example:
  ```ini
  [transport-udp]
  type=transport
  protocol=udp
  bind=0.0.0.0

  [endpoint_internal](!)
  type=endpoint
  context=ucao
  disallow=all
  allow=ulaw
  language=fr

  [auth_userpass](!)
  type=auth
  auth_type=userpass

  [aor_dynamic](!)
  type=aor
  max_contacts=1

  [1000](endpoint_internal)
  auth=1000
  aors=1000
  [1000](auth_userpass)
  username=1000
  password=passer
  [1000](aor_dynamic)
  ```

### Numbering Plan
- Edit `/etc/asterisk/extensions.conf`:
  ```ini
  [ucao]
  exten => _1XXX,1,Dial(PJSIP/${EXTEN})
  ```
- Allows users to call any extension in the 1000-1999 range.

---

## Technical Analysis of Calls
- **Audio Calls:** SIP INVITE, TRYING, RINGING, RTP streams after answer, BYE to hang up.
- **Video Calls:** Enable codecs (H264, VP8) in `pjsip.conf`. Use Wireshark to analyze RTP streams.

---

## Advanced Telephone Services
- **Voicemail:**
  - In `extensions.conf`:
    ```ini
    exten => _1XXX,1,Dial(PJSIP/${EXTEN},7)
    exten => _1XXX,2,VoiceMail(${EXTEN}@BoiteVocale)
    ```
  - In `voicemail.conf`:
    ```ini
    [BoiteVocale]
    1000 => 1234,User1000
    ```
- **Reading Messages:**
  - `exten => #443,1,VoiceMailMain(${EXTEN}@BoiteVocale)`
- **Conference:**
  - `exten => *29,1,ConfBridge(conf)` in `extensions.conf`
  - Define profiles in `confbridge.conf`
- **Call Center:**
  - `exten => 770001122,1,Queue(callcenter)` in `extensions.conf`
  - Define queue in `queues.conf`:
    ```ini
    [centreappel]
    strategy=ringall
    member => local/1001@ucao
    member => local/1002@ucao
    ```
- **IVR with GoogleTTS:**
  - Install `googletts` for dynamic voice prompts.
  - Example:
    ```ini
    exten => 100,1,Answer()
    exten => 100,2,AGI(googletts.agi,"Message de Bienvenue")
    exten => 100,3,Hangup()
    ```
- **Music on Hold:**
  - Convert MP3 to ULAW with sox, configure in `musiconhold.conf`.
- **Call Transfer:**
  - Configure `features.conf` and use T, t, r options in Dial().
- **Parking d’appel:**
  - Configure `res_parking.conf` and include context in `extensions.conf`.

---

## Coupling of Services
- **IVR + Call Center:** IVR redirects calls to different queues.
- **IVR + Music on Hold + Call Center:** Music is defined in `musiconhold.conf` and referenced in `queues.conf`.

---

## Useful Commands and Diagnostics
- **Module Management:**
  - `module show`, `module show like res_pjsip`, `module unload res_pjsip.so`, `module load res_pjsip.so`
- **Extensions:**
  - `dialplan show`, `dialplan show 1000`
- **Active Channels:**
  - `core show channels`

---

## Tests
- **Single Call:** Internal extension-to-extension call
- **Video Call:** (Zoiper pro required)
- **Voicemail, Conference, Call Centre, Music on Hold, IVR, Transfer:** All tested as per configuration

---

## Conclusion
This project demonstrates the implementation of a complete IP telephony infrastructure with Asterisk. From installation to advanced services, it illustrates the flexibility and power of Asterisk for professional use. Its modularity and scalability make it a top choice for robust IP-based communication systems.

---

## Appendices
- Excerpts from `pjsip.conf`, `extensions.conf`, `queues.conf`
- Useful commands for Wireshark and RTP analysis
- Automation and AGI scripts for IVR

---

## Screenshots
See the PNG files in this repository for configuration and interface screenshots.

---

## License
This project is for educational purposes.
