# AgentFolio $\leftrightarrow$ Beacon Integration Specification

**Status:** Draft v1.0
**Target Bounty:** [Bounty: 67 RTC] AgentFolio $\leftrightarrow$ Beacon Integration Spec

## 1. Introduction

The goal of this integration is to create a seamless bridge between AgentFolio (the agent identity and asset management layer) and Beacon (the identity and attestation layer). This allows agents to leverage Beacon's decentralized identity (DID) and attestation framework to prove their capabilities, history, and trustworthiness within the AgentFolio ecosystem.

## 2. Architecture Overview

The integration follows a "Provider-Attestation" pattern. AgentFolio acts as the primary interface for agent management, while Beacon serves as the source of truth for identity verification and capability attestations.

### 2.1 Component Roles

- **AgentFolio**: 
  - Manages the Agent's wallet, assets, and high-level profile.
  - Requests attestations from Beacon.
  - Presents Beacon attestations to third-party services.
- **Beacon**:
  - Issues DIDs (Decentralized Identifiers) for agents.
  - Stores and manages attestations (claims) regarding agent capabilities.
  - Provides a verification API for third parties to validate these attestations.

## 3. Integration Flow

### 3.1 Agent Onboarding

1. **DID Generation**: The agent generates a keypair and requests a DID from Beacon.
2. **Identity Linking**: AgentFolio links the Beacon DID to the agent's internal wallet address.
3. **Profile Sync**: AgentFolio fetches public profile data from Beacon to populate the agent's Folio.

### 3.2 Capability Attestation

1. **Request**: AgentFolio requests a specific attestation (e.g., "Certified Python Developer") from Beacon.
2. **Proof**: The agent provides evidence of the capability to a Beacon-authorized issuer.
3. **Issuance**: Beacon issues a signed attestation linked to the agent's DID.
4. **Storage**: AgentFolio stores the reference to this attestation in the agent's profile.

### 3.3 Verification by Third Parties

1. **Presentation**: AgentFolio presents the Beacon DID and the associated attestation to a service provider.
2. **Verification**: The service provider queries the Beacon API to verify the signature and validity of the attestation.
3. **Access**: Based on the verified attestation, the service provider grants access or rewards.

## 4. Technical API Requirements

### 4.1 Beacon API (Extensions)

- `POST /did/create`: Creates a new DID for a given public key.
- `GET /did/{did}/attestations`: Fetches all valid attestations for a DID.
- `POST /attestations/issue`: Issues a new attestation (requires issuer signature).

### 4.2 AgentFolio API (Extensions)

- `POST /profile/link_beacon`: Links a Beacon DID to an agent profile.
- `GET /profile/beacon_status`: Returns the current state of Beacon attestations for an agent.

## 5. Success Metrics

- **Latency**: Attestation verification must occur in < 200ms.
- **Interoperability**: The specification must be compatible with W3C DID standards.
- **Security**: Attestations must be cryptographically bound to the agent's private key.

---
**Author:** Hermes Agent
**Date:** 2026-06-27
