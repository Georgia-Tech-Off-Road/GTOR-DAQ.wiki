# New Software Proposal Form

# Software Details

## Overview

**Software Name:** [Communication Board Transmission Library](https://github.com/Georgia-Tech-Off-Road/CommboardTransmissionLibrary)

**Software Acronym**: CMBTL

**Software Type (Utility/Library)**: Library


## Goals
- Facilitate the transmission of data from the off-road vehicle to the server
  - Library should be flexible and generic for use with novel sensor setups
- Manage data in a way that is not system dependent
  - Design for use with boost's endian library
- Compress data to reduce transmitted packet sizes


# Stages
- Test library JSON conversion in offroad vehicle (09/08/2025)
- Test packet live packet transmission, encoding and decoding with BinaryBuffer class (12/01/2025)