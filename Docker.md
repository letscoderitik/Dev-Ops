# Containers

Encapsulate all the dependencies & Configuration necessary to run the applications & 
are well defined in docker images

Benefits ---
- Simple Setup
- Portability
- Consistent Env
- Isolations (Between space and network)
- Better resource control
- Scalable app (Horizontal Scalable)

<img width="434" height="195" alt="image" src="https://github.com/user-attachments/assets/6f626633-f497-4766-a39d-f7e96d126726" />


# Virtual Machines

A Virtual Machine (VM) is a software-based emulation of a physical computer.
It runs an operating system and applications just like a physical machine,
but it's entirely virtualized on top of a host system.

When you need strong isolation like completely different ENV due to privacy.

<img width="405" height="194" alt="image" src="https://github.com/user-attachments/assets/2b5040fe-4412-44e2-83f0-b28e4fae35b1" />


# Docker Components

## Docker Client

the component that users interact with to communicate with the Docker ecosystem.

### What it does: 
Accepts user commands (via the Docker CLI or API calls) and 
translates them into API requests sent to the Docker Daemon (dockerd).

<img width="126" height="129" alt="image" src="https://github.com/user-attachments/assets/d2edc328-f8ae-4a3e-b9cd-131988099e86" />

## Docker Host

Docker Host is the machine (physical or virtual) where the Docker Daemon runs and containers are executed.

### What it does: 
The environment that provides the hardware resources (CPU, memory, storage, networking) for running Docker containers.

### Core components on a Docker Host:

Docker Host
├── Docker Daemon (dockerd)
├── Containers (running/stopped)
├── Images (cached locally)
├── Volumes (persistent storage)
└── Networks (bridge, host, overlay, etc.)

<img width="242" height="219" alt="image" src="https://github.com/user-attachments/assets/640fd31a-88d7-4cb7-a756-52780bf4488f" />

## Docker Daemon (dockerd):

The background process running on the host that manages everything — building images, running containers, handling networking and storage.


## Image Registry
Where docker images get stored (like DockerHub)

## Running a container from image
<img width="700" height="255" alt="image" src="https://github.com/user-attachments/assets/6ba158dd-8ac0-4347-8a51-ce0ce2784aff" />

## Building and pushing an image

<img width="697" height="263" alt="image" src="https://github.com/user-attachments/assets/bcdf2115-ed96-424d-b3cf-6c2b027816b6" />





