# Morris Worm Attack Lab

A contained, educational re-implementation of the 1988 Morris Worm, built as part of the SEED Labs "Morris Worm Attack" assignment (https://seedsecuritylabs.org/Labs_20.04/Networking/Morris_Worm/) for COMP 3670: Computer Networks.

 
## ⚠️ Scope and safety
 
This is a **university lab exercise that runs only inside the SEED Internet Emulator** — a
self-contained network of Docker containers on private `10.x.0.0/16` addresses with **no route
to the public Internet**. The worm exploits a *deliberately vulnerable practice server* that
ships with SEED and only works with kernel address randomization turned **off**. It has no
ability to spread, persist, or do anything outside the emulator.
 
**It is not a real worm and must not be run anywhere but the SEED lab environment.** This code
is for coursework and study only.
 

## Overview
 
The Morris worm (November 1988) was one of the oldest computer worms distributed via the Internet, and
the first to gain significant mainstream media attention. 
The techniques used by the Morris Worm involves two main parts:
- Attack: The attack part exploits a vulnerability (or a few of them), so a worm can get
entry to another computer. 
- Self-duplication: The self-duplication part is to send a copy of itself to the compromised machine,
and then launch the attack from there.

This lab helps to gain a better understanding of the behavior of worms, by writing
a simple worm and testing it in a contained environment. We do this through a series of tasks:
 
1. Exploit a known buffer-overflow vulnerability in a provided server to gain remote code execution on one hardcoded host.
2. Have the exploit payload pull down a full copy of the worm onto the newly compromised host once the exploit succeeds.
3. Make the worm pick new targets and repeat the attack, automatically spreading from host to host.
4. Add a self-infection check so the worm doesn't spawn endless copies of itself and DoS the network.
5. Release it in an emulated network and observe it spread exponentially across the network via the map visualization.

Everything runs inside the SEED Internet Emulator, which models hosts, routers, and autonomous systems as Docker containers and provides a live map for visualizing traffic and infection spread.

## Environment & Prerequisites

- SEED Ubuntu 20.04 VM (or any Ubuntu 20.04 with Docker + docker-compose)
- For the **mini Internet (275 nodes)**: at least **8 GB RAM and 2 CPU cores**
- The lab's `Labsetup.zip`, unzipped
- Address randomization disabled on the host:
  ```bash
  sudo /sbin/sysctl -w kernel.randomize_va_space=0
  ```
 
 
## Running it
 
### 1. Start an emulator
 
Nano Internet (15 nodes, for testing):
```bash
cd Labsetup/internet-nano
dcbuild
dcup
```
 
Mini Internet (275 nodes, for the final demo):
```bash
cd Labsetup/internet-mini
dcbuild
./z_start.sh   # brings containers up 10 at a time
```
 
Open the map at **http://localhost:8080/map.html** and set the filter
`icmp and dst 1.2.3.4` (press Enter) to visualize infected hosts.
 
### 2. Release the worm on ONE node
 
```bash
dockps   # list containers + IDs
docker cp worm/worm.py <container-id>:/worm.py
docksh <container-id>
cd /
python3 worm.py
```
 
The worm spreads on its own from there. Watch it propagate on the map; watch resource
usage with `htop` on the VM host.
 
> The worm self-copies by the name `worm.py` so keep that filename.

 
## Reference & license
 
Based on the SEED Morris Worm Attack Lab by Wenliang Du (© 2021), licensed
CC BY-NC-SA 4.0. Lab materials: https://seedsecuritylabs.org/Labs_20.04/Networking/Morris_Worm/
