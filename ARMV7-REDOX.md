# ARMv7 Redox work and the RFC process

The Redox ARMv7-A / AArch32 port is being developed initially for the
Allwinner H3 / Cortex-A7 Orange Pi One, with QEMU used for early integration
testing.

This note is a pointer to the existing RFC process, not an RFC proposal and
not an accepted architecture design.

## When to use the RFC process

Use the process in this repository when an ARMv7 change introduces a
substantial design decision affecting Redox or its stakeholders. Examples may
include changes to public syscall interfaces, architecture-independent kernel
interfaces, process and thread ABI contracts, boot protocols, or other
long-lived interfaces.

Routine implementation work that follows an already reviewed design should
continue through the relevant component's normal contribution workflow.

## Keep architecture and board decisions explicit

For proposals that affect ARMv7 support, document the scope separately:
- ARMv7-A / AArch32 ABI and calling convention choices;
- generic ARM architecture behavior versus Allwinner H3 board-specific behavior;
- boot and image-loading contracts;
- required kernel, userspace, and driver interfaces;
- compatibility and validation expectations.

## Status

The Orange Pi One bring-up is ongoing. This note does not imply that ARMv7
support is complete, nor does it assign or reserve an RFC number.
