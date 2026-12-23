# Networking Basics: Topic 1.1

**Platform:** Cisco NetAcad

**Topic:** The internet, network sizes and connected devices

## 🎯 Goal
Understand what the internet is and what connects to it.

## 🧠 Key ideas
- The internet is a network of networks. No single person or group owns it.
- **TCP** splits and reassembles data. **IP** addresses and routes it.
- **SOHO** means small office / home office.

## 🌐 Network sizes
| Network | What it does |
|---|---|
| Small home | Connects a few computers to each other and the internet |
| SOHO | Lets a home or remote office reach shared resources |
| Medium to large | Schools and companies with many hosts |
| World wide | The internet |

## 🗺️ How it works
```mermaid
flowchart LR
    A[Message] --> B[TCP splits it] --> C[IP routes it] --> D[TCP reassembles it]
```

## 📱 Connected devices
- **Mobile:** smartphones, tablets, smartwatches, smart glasses
- **Home:** security systems, appliances, smart TVs, consoles
- **Other:** smart cars, RFID tags, medical devices
- **Sensors** collect data. **Actuators** act on it.

## 🛡️ SOC and cloud angle
Every connected device is a possible way into a network. A defender should know which devices are connected, keep them updated, change default passwords and watch for unusual traffic.

## 💡 What I learned
- Networks range from a small home to the whole world.
- Many everyday devices are part of a network, not just computers.
