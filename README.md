![Hi! I am Franco — Telecommunications and Software Engineering](https://raw.githubusercontent.com/franco0209/franco0209/main/assets/radio-profile.svg?v=2)

I'm **Franco Jesus Cahua Soto**, a telecommunications and software engineering student. I build private cellular networks and tools that let you explore how signals travel, from a radio link across a mountain to a single bit inside a digital transmission.

**[Plan a radio link ↗](https://franco0209.github.io/radio-link-planner/)**　 ·　 **[Explore PDH Studio ↗](https://franco0209.github.io/pdh-studio/)**　 ·　 [Email me](mailto:fcahua@unsa.edu.pe)

## Private NB-IoT networks

**[Narrowcast-NB](https://github.com/franco0209/Narrowcast-NB) · From a commercial modem to a private core**

A SIM7000G registered over the air six times and delivered a **20-byte UDP packet** using control-plane CIoT. The project also includes a virtual lab for exploring the network without radio hardware.

`SIM7000G` → `USRP` → [OpenAirInterface base station](https://github.com/franco0209/oai-nbiot) → [Open5GS core](https://github.com/franco0209/open5gs-nbiot)

**[NextGENBIoT](https://github.com/franco0209/NextGENBIoT) · A leaner NB-IoT base station**

I'm rebuilding the base station from Narrowcast-NB to make it easier to run and maintain. The container went from **5.3 GB to 244 MB** with UHD included. The random access detector now runs **7× faster** with bit-for-bit identical results.

## Try it in your browser

<table>
<tr>
<td width="50%" valign="top">

[![Radio link and Fresnel zone above terrain](https://raw.githubusercontent.com/franco0209/franco0209/main/assets/terrain.svg)](https://franco0209.github.io/radio-link-planner/)

### [Radio Link Planner](https://github.com/franco0209/radio-link-planner)

**Will a ridge block the link?**

Pick two sites and inspect the terrain, Fresnel clearance and link budget. If the path is blocked, compare taller towers with possible repeater sites.

[Open the map ↗](https://franco0209.github.io/radio-link-planner/)

</td>
<td width="50%" valign="top">

[![E1, E2 and E4 signals](https://raw.githubusercontent.com/franco0209/franco0209/main/assets/bits.svg)](https://franco0209.github.io/pdh-studio/)

### [PDH Studio](https://github.com/franco0209/pdh-studio)

**Where did this bit come from?**

Trace a bit in an E4 stream back to its E1 time slot and sample. Introduce errors and see how they affect alarms and transmission quality.

[Open the emulator ↗](https://franco0209.github.io/pdh-studio/)

</td>
</tr>
</table>

## RF measurements & positioning

| Project | What I measure or model |
| :--- | :--- |
| **[PathScope](https://github.com/franco0209/pathscope-lab)** | Fit and validate path loss models from LoRa and sub-GHz field logs. *Pre-alpha.* |
| **[Channel Characterizer](https://github.com/franco0209/CaracterizadorDeCanal_USRPN210)** | Compare clear and obstructed paths, fading and multipath with two USRP N210 radios or a simulated channel. |
| **[TwoMice-DGPS](https://github.com/franco0209/TwoMice-DGPS)** | Measure antenna response with a VNA and evaluate differential GPS accuracy with two receivers. |

## Production software

**ElectroTotal** · Private CRM/ERP in production for a technical services company. I built the service workflows, attendance tracking and electronic invoicing for Peru's SUNAT using NestJS, React and PostgreSQL.

---

Open to **internships and collaborations** in telecom, IoT and full-stack development.  
[fcahua@unsa.edu.pe](mailto:fcahua@unsa.edu.pe) · [All repositories](https://github.com/franco0209?tab=repositories)
