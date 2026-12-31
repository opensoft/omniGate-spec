# Trial: Linux inside a throwaway Windows machine

This is the record of [task 2.1](../tasks.md). On December 30, 2026 the owner allowed one throwaway
machine for it. The author ran it by script on the same evening and then deleted the machine and its
disk.

**Result: every check of the task passed.** Linux and rootless Docker ran inside a Windows virtual
machine with nobody signed in.

| Used | Version |
| --- | --- |
| Windows | Server 2025 Standard, evaluation, 10.0.26100.32230 |
| Windows Subsystem for Linux | 3.0.5.0, kernel 6.18.58.1 |
| Linux | Ubuntu 26.04.1 |
| Docker | 29.10.2, rootless |
| Virtual machine | 4 processors, 8 GB of memory, no network adapter, configuration version 12.0, on an AMD processor with Windows 11 |

## The checks of the task

| Check | Measured |
| --- | --- |
| Linux stays up without work | The same running Linux after 61 minutes |
| Linux comes back after a restart of Windows | Ready 17 seconds after Windows started, nobody signed in |
| Rootless Docker runs a container without a network and removes it | One harmless command ran. No container, process or control group was left |
| Processors | A limit of 0.5 used 5.1 seconds in 10, a limit of 1.4 used 14.2 |
| Memory | The command ended as out of memory at 128 MB |
| Processes | 60 were asked for, and never more than 20 ran |
| Time | A command of 600 seconds ended after its 10 seconds |
| Output | 30 MB were printed and 0.6 MB kept. The output folder stopped at 16 MB |
| Limits set by root, with Docker's own left out | Processors and memory held, and Docker kept working |
| The observer sees every start | 22 of 22 before the restart and 4 of 4 after it, one of them a container that Docker started by itself |
| Open network ports | None belongs to our programs. Linux has 53 for names and 323 for its clock, on its internal addresses only. Windows opened 53, 137 to 139 and 445 on the internal network that it shares with Linux |

A second observer followed the Linux kernel instead of Docker and counted the same starts.

## What else it showed

| Question | Answer | Follows from it |
| --- | --- | --- |
| Does Linux come back when it ends while Windows keeps running? | Not through the retry of a Windows task. Nothing happened for 6 minutes. A loop of our own had it ready after 11 and 12 seconds | omniKeeper starts Linux again by itself |
| Can Linux start a Windows program? | Not with that switch off. Seven tries failed, as root, as the job's account and from a container. With the switch on, every try outside a container worked | omniSupervisor tries it after each start of Linux |
| Does an entry in Linux show that the switch is off? | No. The entry `WSLInterop` stays there and says `enabled` in both cases | Only a real try counts |
| Does Linux see Windows folders? | With the drives switched off it still got one read-only folder with graphics drivers. Switching graphics off removed it | Three switches and not two |
| Can the job reach the graphics device? | The device file `/dev/dxg` stays, and every account in Linux may open it. A container does not see it | It stays out of the container |
| Does Docker start a container by itself after a restart? | Yes, when the container asks for it | omniSupervisor switches that off and reads it back |

## What it did not show

- **omniKeeper as a Windows service.** Linux belonged to an ordinary local account that may not sign
  in, and a Windows task started it. Task 2.2 has to show the same for a service.
- **Windows 11 or a managed machine.** This was Windows Server, joined to nothing.
- **Every limit set by root.** Only processors and memory were tried without Docker's own limits. omniSupervisor's tests try the others.
- **That a hostile program is held.** The commands only used up their own small limits.
- **Anything about omniManager.** It has no code yet.

Two mistakes in the scripts were fixed in the same machine, before any check had run. After the second
one, Linux was set up again from the start. The owner keeps the scripts and the measured output. They
are not published, because they name a private machine.
