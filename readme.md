# SealHUD

**SealHUD** is a modern and advanced web-based HUD for **RaceRoom Racing Experience**.

Originally inspired by the OtterHud project, SealHUD is now a fully independent project with its own identity, architecture, and long-term vision, focused on stability, customization, and continuous evolution.

---

## 🧩 About the Project

SealHUD is an actively maintained project that delivers a modern HUD experience for the RaceRoom community, featuring:

- Redesigned and modernized widgets  
- Improved telemetry integration and data accuracy  
- Compatibility with the latest RaceRoom versions  
- Ongoing maintenance and feature improvements by the SealHUD Team  

The goal is to provide a reliable, flexible, and future-proof HUD for sim racers.

---

## 🗂️ Repository Structure

This repository is the **production repository**, hosted via **GitHub Pages**.  
It is the URL used directly by RaceRoom to load the SealHUD WebHUD in-game.

👉 **Development does NOT happen in this repository.**

The official development repository, where the source code, new features, and fixes are maintained, is:

🔧 **Development repository:**  
https://github.com/sealhud/sealhud_source/

If you want to contribute, report issues, or follow development progress, please use the repository above.

---

## 🚀 How to Use

1. In your **Steam Library**, right-click on *RaceRoom Racing Experience* → **Properties** → **Launch Options**  
2. Add the following parameter: -webHudUrl=https://sealhud.github.io/
3. Make sure your **CrewChief** or **dash.exe** is updated to the latest version (only one of the two is required):  
👉 [Download CrewChief](https://thecrewchief.org/forumdisplay.php?28-Download-and-Links)<br>
👉 [Download dash.zip (latest)](https://sealhud.github.io/dash.zip)

### Troubleshooting: Port 8070 Conflict

RaceRoom's shared memory telemetry uses local **TCP port 8070** by default. 
Certain third-party background services (such as **Razer Haptic**) also occupy this port, causing a conflict that prevents SealHUD from connecting.

To resolve this, check if TCP port 8070 is currently in use on your PC (via Windows Resource Monitor / `resmon.exe` under **Network > Listening Ports**). 
If there is a conflict, choose one of the following options:

1. **Disable the conflicting service:** Open Windows Services (`services.msc`), locate the conflicting service (e.g., Razer Haptic Service), stop it, and set its startup type to **Disabled**.
2. **Change the WebSocket port (CrewChief users):**
   * Open **CrewChief**, select **RaceRoom**, and go to **Properties**.
   * Search for **Crew Chief data Websocket port** and change it from `8070` to an available port (e.g., `8072`), then save and restart CrewChief.
   * Update your RaceRoom Steam Launch Options to match the new port:
     ```text
     -webHudUrl=https://sealhud.github.io/?ws=localhost:8072
     ```
     *(Replace `8072` with the exact port number you configured in CrewChief. You can also check the original reference in the [SealHUD Forum Thread](https://forum.kw-studios.com/index.php?threads/sealhud-webhud.20675/page-21#post-261276)).*

---

## 🤝 Contributing

Contributions are very welcome!  
If you want to help with development or maintenance, please open issues or pull requests in the **development repository**.

Every contribution helps improve SealHUD for the entire community.

🔗 Special thanks to [CORSFIX](https://www.corsfix.com) for providing a reliable CORS proxy service.

---

## 💬 Discussion & Updates

You can follow news, updates, and discussions about SealHUD here:

🔗 [KW Studios Forum Thread](https://forum.kw-studios.com/index.php?threads/sealhud-webhud.20675/)

---

## ⚖️ License & Credits

> **Note:** All code in this project is licensed under the [MIT License](LICENSE).

© 2026 **Diego Junges** and SealHUD contributors.

---

## ☕ Support the Project

If you enjoy using SealHUD and would like to support continued development, donations are greatly appreciated.  
Your support helps maintain the project and fund future improvements.

🔗 [PayPal Donation Link](https://www.paypal.com/donate/?hosted_button_id=85SPZAJT797MS)

---

### Drive Safe,  
**SealHUD Team**
