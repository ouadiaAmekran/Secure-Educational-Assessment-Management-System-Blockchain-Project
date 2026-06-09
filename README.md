# Secure Educational Assessment Management System — Blockchain Project

## Overview

This project addresses a fundamental trust problem in educational systems: how can institutions, students, and employers be confident that academic records, exam results, and certificates are authentic, unaltered, and permanently verifiable? The answer built here uses blockchain technology to create a tamper-proof, decentralized ledger for managing educational assessments.

Academic credential fraud is a real and costly problem globally. Traditional centralized databases can be manipulated by insiders, are vulnerable to cyberattacks, and create single points of failure for verification. Blockchain eliminates these vulnerabilities by distributing trust across a network and making any alteration to records cryptographically detectable.

## What Was Built

The system was implemented on a blockchain platform (Ethereum or Hyperledger), with smart contracts written in Solidity defining the rules governing how assessment records are created, updated, and queried. A smart contract is a self-executing program that lives on the blockchain — once deployed, its logic cannot be changed by any single party, providing institutional-grade guarantees of integrity.

When an exam result or certificate is issued, it is hashed and recorded on the blockchain through a smart contract transaction. The hash uniquely fingerprints the document: any subsequent modification, however small, produces a completely different hash, making tampering immediately detectable. RSA encryption was used to ensure that only authorized parties can write to the ledger, while read access for verification can be made public.

The Web3 integration layer connects the blockchain backend to a React-based frontend, allowing students to view their records, institutions to issue credentials, and employers to verify authenticity — all through a standard web interface, with the blockchain providing the underlying trust layer invisibly.

## Why This Project Matters

Blockchain development requires understanding both distributed systems and cryptographic principles — a technically demanding combination. Implementing smart contracts correctly requires careful reasoning about security, gas efficiency, and the immutability constraints of on-chain logic: bugs in deployed contracts cannot simply be patched.

This project also demonstrates systems thinking applied to an institutional problem. The technical choices — which blockchain platform, public versus permissioned ledger, on-chain versus off-chain storage — each involve real tradeoffs between decentralization, cost, privacy, and performance that had to be reasoned through carefully.

## Technologies Used

Blockchain (Ethereum / Hyperledger), Solidity, Smart Contracts, Web3.js, RSA encryption, React.
