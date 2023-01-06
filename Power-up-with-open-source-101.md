Welcome to the PowerUpWithOpenSource101 wiki!

About
---
This is a hands-on session where you will be introduced to virtualization and containers for building your own computing environment to use open source software. You will be introduced to 
* [Virtualbox](https://en.wikipedia.org/wiki/VirtualBox)
* [Docker](https://en.wikipedia.org/wiki/Docker_(software)) 
* [Github Codespaces](https://github.com/features/codespaces)

At the end of the session you will become familiar with three of the popular and easily accessible tools used by software developers for your future endeavours with opensource software in industry and/or academic research.

### Why Virtualbox?
This is a hypervisor developed by Oracle Corporation supporting the creation and management of guest virtual machines running "Windows, Linux, [BSD](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution), [OS/2](https://en.wikipedia.org/wiki/OS/2), Solaris, [Haiku](https://en.wikipedia.org/wiki/Haiku_(operating_system)), and [OSx86](https://en.wikipedia.org/wiki/Hackintosh),[[7]](https://en.wikipedia.org/wiki/VirtualBox#cite_note-DmYau-7) as well as limited virtualization of macOS guests on Apple hardware."

Virtualbox is an OS-level virtualization that lets you run a fully containerized operating system with very good emulated hardware support (with some not-very-impeding limitations). There are several alternatives to Virtualbox like Qemu, Vargant, VMware, and many others. Virtualbox is easy to use, powerful and provides easy resource management. Once we are familiar with Virtualbox, we will be ready to explore other solutions for container management on our own.

### Why docker?

Docker is a popular containerization platform that allows full utilization of hardware resources with a curated repository of containers of several linux flavours and software that you might want to use, set up as a running container for development or as a service. One can also use it for building a reproducible environment for running specific or developed software. This environment can be shared easily for reproducing the results without worries of compatibility of installed versions of the same software on the collaborator's system. 

There are several less, equally or more powerful systems for containerization and container orchestration like podman, chroot, nspawn, LXC, Singularity and many others. Docker, actively developed since 2013, has turned out to be a very popular solution for OS-level virtualization with a reduced overhead (as in full OS-level virtualization solutions like Virtualbox and Qemu or paravirtualization like Xen or User-mode linux) along with other supported features like 
* file system isolation
* Copy on Write mechanisms
* memory limitations
* network isolation
* nested virtualization
* checkpointing (experimental)
* root privilege isolation

We will not delve into the details of the above, rather, we will look at basic usage of docker as an environment for development.

### Why Codespaces?

You can have access to fully configured development environments for free (upto 60 hours of computing time a month and 15 GB of storage) or more (upto 32 cores, paid). This can help in circumventing cost-prohibitive access to computing rsources. This development environment in the cloud can be customized according to your needs starting with provided templates. You should check [GitHub Student Developer Pack](https://education.github.com/pack) if you are a student or [GitHub Classroom](https://classroom.github.com/) if you are a teacher.