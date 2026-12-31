# Add omniManager, for combination tests only

Status: ratified
Ratified: 2026-12-31 by Brett Heap at `c3cc17bc`. See the [record](review/ratification.md).

## Why

The omniGate service is merged. It decides which machine runs a job, but so far only a made-up
machine has ever answered it. **omniManager** is the real program on that machine. It asks for work,
chooses a worker copy, runs the job and proves the end. Nothing can run on a real machine without it.

A first version should prove the hardest part before anything else is added: that one approved job
starts at most once and leaves nothing behind, also when the machine is cut off or restarts halfway.
That can be shown with one fixed command, without GitHub, keys, agents or real input.

## What Changes

- **Add omniManager to omniGate-code.** It is a Windows service that decides and answers to
  omniGate. **omniKeeper**, a small program in Windows, keeps Linux running. **omniSupervisor**, a
  service inside Linux, runs one command at a time in a fixed container and watches it.
- **Start it in one mode only, the combination test.** It runs on a throwaway test machine and
  refuses to start on a machine that an organization manages.
- **Let the omniGate service start for a combination test.** Today it offers the standalone test only.
  Real work stays refused.
- **Publish what the service sends to a machine,** with examples that a program in another language
  can check.
- **Close the gaps between the service and a real machine.** Until now the made-up machine shared the
  service's knowledge, so nobody noticed them. The service checks a value in the result that it never
  sends. It does not say whether a refused choice was at fault. A failed command without an output and
  a machine that is not fit cannot be reported. One lost answer can end a healthy job. And nobody
  notices a machine that was set back to an earlier moment. A run that a time limit stopped cannot say
  so either.
- **Let the test kit serve a machine from outside,** with its own identity, and lose answers or cut
  contact at a named step.
- **Allow Rust and .NET for the machine side.** omniManager and omniSupervisor are Rust, and omniKeeper is
  .NET 10. The constitution names Python on Linux for all code today.

## Not in this version

GitHub and its runners, keys and secrets, agents and openBot, jobs that need Windows, open internet,
client data, real leases, joining an organization, the signed installer, updates, more than one job
at a time, machines that people also use, and every need that the omniGate service itself refuses.

## Capabilities

### New Capabilities

- `omnimanager`: what the first omniManager does on a machine, what it refuses and how it is tested

### Modified Capabilities

- `omnigate-service`: starts for a combination test too, publishes its answers to machines, and its
  test kit can serve a real machine side

## Impact

- **omniGate-code:** a new folder for the machine side and two more languages. In the service, every call
  of a machine changes, and so do the stored records, the formats for health and results, the settings
  and the test kit
- **omniGate-spec:** one new specification, one changed one and one line of the constitution
- **Real machines:** none. No machine or account of an organization is touched
