# GeMM Accelerator Design

## Overview

This project focuses on the design and verification of a hardware accelerator for General Matrix Multiplication (GeMM), developed as part of my Master's studies at KU Leuven.

The accelerator was designed to support parallel matrix computation through a structured Multiply-Accumulate (MAC) architecture, with emphasis on datapath organization, control logic, memory interfaces and hardware verification.

## Architecture

The project includes a **512-MAC processing architecture**, organized as a **16×32 array**. I also worked on an extended **3D MAC architecture (32×8×2)**, exploring parallel computation and the organization of processing elements.

Key design aspects included:

- Parallel MAC-based computation.
- Datapath and control logic design.
- Processing-element organization.
- Memory interface design and integration.
- Functional verification and simulation.

## Verification

The design was simulated and verified using **QuestaSim**.

Six workloads were successfully tested, validating the accelerator's functional behavior across the implemented configurations.

## Tools and Technologies

- Hardware Description Language (VHDL)
- QuestaSim
- Digital Hardware Design
- RTL Development and Verification
- GeMM Architecture
- MAC-based Processing

## Project Report

The detailed project report is available in this repository:

📄 [Project Report](Report.pdf)

It provides further information about the architecture, implementation decisions, verification methodology and results.

## Academic Context

Developed as part of my Master's studies in Electronic Engineering – Embedded Systems, with an Erasmus study period at KU Leuven.

