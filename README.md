# Encrypted Network Traffic Classification using ET-BERT

This repository contains the implementation and experimental evaluation of an encrypted network traffic classification project developed for the Advanced Computer Networks course. The project reproduces the ET-BERT framework on packet-level TLS 1.3 traffic and adapts it to classify encrypted application categories and anonymization traffic types using flow-level Darknet datasets.

## Why This Matters in Computer Networks

Modern network traffic is heavily encrypted through protocols such as TLS 1.3, VPN tunnels, and the Tor anonymity network. While encryption protects user privacy, it breaks traditional network monitoring techniques. Port-based classification is no longer reliable because applications frequently use dynamic ports or multiplex over standard HTTPS ports (TCP 443), and Deep Packet Inspection (DPI) cannot read encrypted payloads.

In Advanced Computer Networks, classifying encrypted traffic without decrypting packet payloads is essential for several core network operations:

- **Quality of Service (QoS) and Traffic Engineering:** Routers and SDN controllers can prioritize latency-sensitive flows such as VoIP and video streaming over background file transfers or P2P traffic.
- **Network Visibility and Policy Enforcement:** Enterprise and campus network administrators can identify unauthorized VPN tunnels, Tor usage, or restricted applications while preserving end-to-end encryption.
- **Network Security and Intrusion Detection:** Identifying darknet and anonymized traffic patterns helps firewalls and Intrusion Detection Systems (IDS) flag suspicious communication channels early.

## How the System Works

This project uses **ET-BERT** (Encrypted Traffic Bidirectional Encoder Representations from Transformers), a pre-trained Transformer architecture designed specifically for network datagram representation. Instead of decrypting payloads, the model learns contextual patterns directly from traffic sequences using word, position, and segment embeddings (`word_pos_seg`) with a fully visible Transformer encoder.

The workflow operates in two ways depending on the data format:

1. **Packet-Level Representation (Phase 1):** Uses pre-tokenized packet byte sequences from real-world TLS 1.3 traffic to fine-tune ET-BERT directly for fine-grained service identification.
2. **Flow-Level Adaptation (Phases 2 and 3):** Adapts tabular network flow statistics (CIC-Darknet2020) for ET-BERT through a structured preprocessing pipeline:
   - Cleaning label inconsistencies, whitespace, missing values, and infinite entries.
   - Dropping host-specific identifiers (`Flow ID`, `Src IP`, `Src Port`, `Dst IP`, and `Timestamp`) so the classifier learns behavioral traffic patterns rather than memorizing IP addresses, while retaining `Dst Port` as a network service signal.
   - Performing a stratified 80/10/10 train, validation, and test split before feature scaling and resampling to prevent data leakage.
   - Fitting `StandardScaler` strictly on the training split and balancing minority classes with `RandomOverSampler` on the training set only.
   - Rounding normalized flow features to 2 decimal places and converting each flow record into a space-separated text sequence (`text_a`) saved in TSV format for ET-BERT fine-tuning.

## Project Phases and Scope

The experiments are organized into three sequential notebooks inside the `notebooks/` directory:

1. **Phase 1 - Baseline Reproduction (`01-encrypted-network-traffic-classification.ipynb`)**
   - **Dataset:** CSTNET-TLS 1.3 (Packet-level)
   - **Classification Task:** Application and website-level classification across 120 encrypted TLS 1.3 web services.
   - **Goal:** Establish a baseline by reproducing the fine-tuning workflow from the original ET-BERT paper.

2. **Phase 2 - Darknet Application Type Classification (`02-encrypted-network-traffic-classification-darknet.ipynb`)**
   - **Dataset:** CIC-Darknet2020 (`Darknet.CSV`)
   - **Classification Task:** Application Type classification across 8 categories (`Audio-Streaming`, `Browsing`, `Chat`, `Email`, `File-Transfer`, `P2P`, `VOIP`, and `Video-Streaming`).
   - **Goal:** Evaluate how well ET-BERT distinguishes specific user application behaviors from flow-level telemetry.

3. **Phase 3 - Darknet Traffic Type Classification (`03-encrypted-network-traffic-classification-darknet-2.ipynb`)**
   - **Dataset:** CIC-Darknet2020 v2.0 (`Darknet_v2.0.CSV`)
   - **Classification Task:** Traffic Type classification across 4 network tunneling and encryption categories (`Non-Tor`, `NonVPN`, `Tor`, and `VPN`).
   - **Goal:** Detect whether network flows belong to regular traffic or anonymized darknet channels.

## Experimental Results

All experiments were fine-tuned on dual NVIDIA Tesla T4 GPUs using the pre-trained ET-BERT checkpoint.

| Phase | Dataset | Labeling Level | Classes | Train Instances | Validation / Test Size | Epochs | Batch Size | Seq Length | Learning Rate | Validation Acc. | Test Acc. |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phase 1** | CSTNET-TLS 1.3 | Application / Website | 120 | 465,367 | 58,171 | 3 | 32 | 128 | 2e-5 | 92.25% | **92.17%** |
| **Phase 2** | CIC-Darknet2020 | Application Type | 8 | 310,528 (Resampled) | 15,857 | 4 | 64 | 256 | 3e-5 | 83.65% | **83.96%** |
| **Phase 3** | CIC-Darknet2020 v2.0 | Traffic Type | 4 | 353,260 (Resampled) | 15,857 | 3 | 64 | 256 | 3e-5 | 97.24% | **97.25%** |

### Key Networking Observations

- **Traffic Type vs. Application Type:** Separating tunneling mechanisms (`Non-Tor`, `NonVPN`, `Tor`, `VPN`) achieved 97.25% test accuracy because encapsulation protocols leave strong statistical signatures in packet timing and flow lengths. Classifying fine-grained application types (83.96%) is harder because different services like Chat, Email, and VoIP share overlapping flow patterns once wrapped inside VPN or Tor tunnels.
- **Packet-Level Context:** Even with 120 distinct classes, packet-level TLS 1.3 classification reached 92.17% test accuracy in 3 epochs, showing that contextual datagram representations remain highly effective under modern encryption.

## Repository Structure

```text
Encrypted-Network-Traffic-Classification-ET-BERT/
├── notebooks/
│   ├── 01-encrypted-network-traffic-classification.ipynb
│   ├── 02-encrypted-network-traffic-classification-darknet.ipynb
│   └── 03-encrypted-network-traffic-classification-darknet-2.ipynb
├── .gitignore
├── requirements.txt
└── README.md