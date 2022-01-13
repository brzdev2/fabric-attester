# fabric-attester

Provides low-level hardware control and runtime diagnostic capabilities for secure memory and platform negotiation.

## Overview

`fabric-attester` is a sophisticated framework designed for deep introspection and control over system hardware components. It acts as a bridge for managing hardware state, performing secure attestation, and managing critical runtime configurations at a very granular level. It is built upon foundational C code and utilizes Terraform for managing its underlying infrastructure.

The repository integrates low-level drivers, platform-specific communication protocols, system utilities, and secure measurement techniques to facilitate hardware monitoring, memory fabric negotiation, and platform security assurances.

## Features

*   **Low-Level Hardware Control:** Provides access and control methods for underlying hardware components necessary for system operation and verification.
*   **Secure Memory Negotiation:** Implements mechanisms for securely negotiating memory configurations across the platform.
*   **Runtime Diagnostics:** Offers detailed runtime diagnostic capabilities for monitoring system state and identifying potential runtime issues.
*   **Platform Attestation:** Includes frameworks for generating secure attestation measurements, confirming the integrity and state of the system.
*   **System Internals Management:** Handles communication and interaction with critical system structures (e.g., CPU configuration registers, memory structures, kernel internal data).

## Setup and Installation

`fabric-attester` requires a development environment capable of compiling complex C code and manages its infrastructure through Terraform.

### Prerequisites

*   A machine with access to development tools (GCC, etc.).
*   Terraform installed for infrastructure provisioning.

### Cloning the Repository

```bash
git clone https://github.com/brzdev2/fabric-attester.git
cd fabric-attester
```

### Building and Deployment

1.  **Infrastructure Configuration:** Use Terraform to configure and provision the necessary infrastructure:

    ```bash
    terraform init
    terraform plan
    ```

2.  **Compilation:** Due to the nature of the project, the core functionalities are primarily compiled C code interacting directly with hardware firmware interfaces. The appropriate compilation process must be followed based on the target architecture.

## Repository Structure

*   `src/`: Contains the core C source code implementing hardware interaction, memory fabric management, device drivers, security functions, and system utilities.
*   `infrastructure.tf`: Terraform files defining the system configuration.
*   `variables.tf`: Definitions of input variables used in the configuration.
*   `terraform_plan`: Recorded execution plan outputs.