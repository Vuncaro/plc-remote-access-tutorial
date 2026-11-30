# Remote PLC Access with a Raspberry Pi

<img width="400" alt="Raspberry Pi acting as a remote bridge between a PLC and an engineering PC" src="https://github.com/user-attachments/assets/8cb12c2b-b025-4e64-8a0e-be8e74a9cd64" />

A free, practical guide to programming, monitoring and debugging a PLC **from anywhere**, as if the programming cable were plugged into your laptop. It uses a Raspberry Pi, **ZeroTier** and **VirtualHere** (USB over IP). You don't need port forwarding, a static IP or an industrial VPN router.

## 📥 Download

**[Remote_PLC_Access_RaspberryPi.pdf](docs/Remote_PLC_Access_RaspberryPi.pdf)**: v1.1, 16 pages, free, no sign-up.

## How it works

```
Engineering PC (PLC software)
        │
        │  ZeroTier virtual LAN (encrypted, outbound only)
        ▼
Raspberry Pi (next to the PLC)
        │  VirtualHere USB redirection
        ▼
PLC  (USB / RS232 / RS485 / Ethernet via USB adapter)
```

The Pi doesn't route PLC traffic. Instead, it **extends the physical USB interface** over the network, so the PLC software on your PC sees a locally connected device. Because of this, it works with most PLC brands and protocols (Omron Host Link, Modbus, Siemens MPI, …) without any changes.

## What's inside

1. **Executive overview**: when this approach makes sense, and when it doesn't
2. **System architecture**: communication flow, the roles of ZeroTier and VirtualHere, latency
3. **Hardware**: supported PLC interfaces, adapters, choosing a Pi, cabinet installation
4. **Network configuration**: installing ZeroTier and VirtualHere, optional VNC
5. **USB redirection deep dive**: free vs. paid VirtualHere, common issues and fixes
6. **Full installation walkthrough**: step by step, with a connection test and a troubleshooting checklist
7. **Practical use cases**: commissioning, remote client support, labs, emergency diagnostics
8. **Limitations**
9. **Security & ethical notice**
10. **Conclusion**

## What you need

| Remote site | Engineering side |
|---|---|
| Raspberry Pi 3 or newer + stable power supply | Windows PC with your PLC software |
| PLC cable, or a USB → RS232/RS485/Ethernet adapter | ZeroTier client |
| Internet access (wired preferred) | VirtualHere client |

## ⚠️ Read before using

- **Not for safety-critical systems** (SIL-rated), deterministic real-time control or high-availability production infrastructure. Use it for programming, monitoring and diagnostics only.
- **Only use it on systems you are authorized to access.** Get written permission from the owner before installing anything on site.
- **Keep your ZeroTier network private** and manually approve every member. Anyone you admit to the network can reach the Pi.
- The free VirtualHere server has **no password protection**. Treat ZeroTier membership as your access control, and disconnect the Pi when you aren't using it.
- Keep the Pi's OS and all software up to date. Security remains the implementer's responsibility.

## 💬 Feedback

Questions, corrections or setups you've tested with specific PLCs are very welcome. Please [open an issue](../../issues).

## License

The guide is shared under [CC BY 4.0](LICENSE). You're free to share and adapt it as long as you credit the author.

© 2026 Mauro Crespo
