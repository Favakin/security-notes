# Networking Basics: Topic 1.2

**Platform:** Cisco NetAcad

**Topic:** Personal data, bits and data transmission

## 🎯 Goal

Understand what network data is and how it travels.

## 🧠 Key ideas

- A **bit** (binary digit) is the smallest piece of data: 0 or 1.
- **8 bits = 1 byte.**
- **ASCII** (American Standard Code for Information Interchange) represents each character with 8 bits.
- **Media** is the physical medium that signals travel on.

## 👤 Types of personal data

| Type | How it is collected | Example |
| --- | --- | --- |
| Volunteered | You share it yourself | Social media profile |
| Observed | Your actions are recorded | Phone location |
| Inferred | Worked out from other data | Preferences from card purchases |

## 🔢 ASCII examples

| Character | Bits |
| --- | --- |
| A | `01000001` |
| 9 | `00111001` |
| # | `00100011` |

## 🗺️ How it works

```mermaid
flowchart LR
    A[Data] --> B[Bits] --> C[Signals] --> D[Media] --> E[Destination]
```

| Signal | Sent as | Medium |
| --- | --- | --- |
| Electrical | Pulses of electricity | Copper wire |
| Optical | Pulses of light | Fibre-optic cable |
| Wireless | Radio, microwave or infrared waves | Air |

## 🛡️ SOC and cloud angle

Personal data is valuable to attackers, so a defender should know what is collected and protect it, both when stored and while it travels. Encryption (for example HTTPS or secured Wi-Fi) helps stop others from reading data in transit.

## 💡 What I learned

- Everything a computer handles is stored and sent as bits.
- Homes mostly use copper cables or Wi-Fi; larger networks use fibre for long distances.
