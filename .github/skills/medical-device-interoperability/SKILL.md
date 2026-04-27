---
name: medical-device-interoperability
description: Ensures software systems can reliably and securely exchange data with medical devices, following industry standards and regulatory requirements.
---

# SKILL: Medical Device Interoperability

## Purpose

Enable seamless, secure, and standards-based data exchange between software systems and medical devices to support clinical workflows and patient care.

---

## Trigger Conditions

Invoke when:
- Integrating with new or existing medical devices
- Implementing device data ingestion, processing, or export
- Updating device communication protocols or standards
- Regulatory or standards changes (e.g., HL7, FHIR, DICOM)

---

## Required Analysis

1. Identify Device Interfaces
   - Supported protocols, data formats, and standards
   - Security and authentication requirements

2. Evaluate:
   - Data integrity and validation mechanisms
   - Error handling and fault tolerance
   - Compliance with interoperability standards
   - Security of device communication

3. Identify Interoperability Risks
   - Data loss or corruption
   - Incompatibility with device standards
   - Security vulnerabilities in device integration

---

## Enforcement Rules

- Non-compliance with standards → BLOCK
- Unsecured device communication → FAIL
- Data mapping errors or loss → FLAG
- Incomplete device interface documentation → CONDITIONAL

---

## Required Output

- Interoperability Risk Level
- Device Interface and Protocol Mapping
- Standards Compliance Evidence
- Security Assessment Summary
