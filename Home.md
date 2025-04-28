<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EZLogger</h1>
<p>Welcome to the <strong>EZLogger</strong> project wiki!</p>
<p>EZLogger is a Microsoft Word VSTO Add-in built using <strong>VB.NET</strong>, <strong>WPF</strong>, and <strong>WinForms hosting</strong>. Its purpose is to help forensic analysts process reports more efficiently by automating metadata extraction, managing due dates, facilitating alert tracking, and assisting with document property population.</p>
<p>This wiki is intended for:</p>
<ul>
<li>
<p><strong>Developers</strong> enhancing or maintaining EZLogger.</p>
</li>
<li>
<p><strong>Analysts</strong> curious about internal functionality.</p>
</li>
<li>
<p><strong>Future contributors</strong> seeking to understand the structure, conventions, and workflows.</p>
</li>
</ul>
<hr>
<h1>Table of Contents</h1>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68101022-a34c-8009-8a3c-571d5f7c0660#project-overview">Project Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Setup-Guide">Setup Guide</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Architecture-Overview">Architecture Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Configuration-Management">Configuration Management</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/User-Controls-&amp;-Forms">User Controls &amp; Forms</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Task-List-and-Alerts-System">Task List and Alerts System</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Report-Processing-Workflows">Report Processing Workflows</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Utilities-and-Reusable-Helpers">Utilities and Reusable Helpers</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Testing-and-Dummy-Data">Testing and Dummy Data</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Coding-Standards">Coding Standards</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Future-Enhancements">Future Enhancements</a></p>
</li>
</ul>
<hr>
<h1>Project Overview</h1>
<p>EZLogger streamlines the forensic reporting workflow inside Microsoft Word by integrating:</p>
<ul>
<li>
<p><strong>Patient identification automation</strong> (extraction of custom document properties).</p>
</li>
<li>
<p><strong>Due date calculation</strong> for critical Penal Code reports.</p>
</li>
<li>
<p><strong>Custom Task Lists</strong> to manage outstanding follow-ups.</p>
</li>
<li>
<p><strong>Alerting system</strong> based on patient or county-specific triggers.</p>
</li>
<li>
<p><strong>Seamless integration</strong> with SharePoint (via synced local folders).</p>
</li>
<li>
<p><strong>Support for PDF conversion</strong> and eventual metadata-driven document searching.</p>
</li>
</ul>
<p>It maintains clean separation of concerns between UI, business logic, and data persistence using:</p>
<ul>
<li>
<p>Dedicated <strong>Handlers</strong> for form logic.</p>
</li>
<li>
<p>Reusable <strong>Helper modules</strong>.</p>
</li>
<li>
<p><strong>DTOs</strong> for transferring structured data between logic and views.</p>
</li>
</ul>
<p>Development adheres to a pragmatic semi-MVVM model customized for the constraints of VSTO.</p>
<hr>
<h1>Developer Quick Facts</h1>

Area | Approach
-- | --
UI Hosting | WPF UserControls inside WinForms ElementHost
Core Language | VB.NET (.NET Framework 4.7.2)
Data Storage | Local SQLite database (for MVP), transitioning to SQL Server
Configuration | JSON files (local_user_config.json, global_config.json)
Office Integration | Word VSTO Add-in with Ribbon customizations
Git Repository | Private GitHub repo with potential for future Wiki/public expansion


<hr>
<h1>Contribution Guidelines (WIP)</h1>
<ul>
<li>
<p>Follow <a href="https://chatgpt.com/c/Coding-Standards">Coding Standards</a> for naming, error handling, and documentation.</p>
</li>
<li>
<p>Before editing Helpers or Handlers, check if the feature is already covered.</p>
</li>
<li>
<p>Propose major design changes via GitHub Issues or Discussions first.</p>
</li>
</ul>
<hr>
<h1>See Also</h1>
<ul>
<li>
<p><a href="https://chatgpt.com/c/Configuration-Management">Configuration Management</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Task-List-and-Alerts-System">Task List and Alerts System</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Utilities-and-Reusable-Helpers">Utilities and Reusable Helpers</a></p>
</li>
</ul>
<blockquote>
<p>"Build for the analyst, debug for the developer, document for the future." 🚀</p>
</blockquote>
<hr>
<h2>Last Updated: April 28, 2025</h2>
<hr>
<h1>Next Steps</h1>
<p>You can start exploring by heading to the <a href="https://chatgpt.com/c/Setup-Guide">Setup Guide</a>.</p>
<hr></body></html><!--EndFragment-->
</body>
</html># EZLogger

Welcome to the **EZLogger** project wiki!

EZLogger is a Microsoft Word VSTO Add-in built using **VB.NET**, **WPF**, and **WinForms hosting**. Its purpose is to help forensic analysts process reports more efficiently by automating metadata extraction, managing due dates, facilitating alert tracking, and assisting with document property population.

This wiki is intended for:
- **Developers** enhancing or maintaining EZLogger.
- **Analysts** curious about internal functionality.
- **Future contributors** seeking to understand the structure, conventions, and workflows.

---

# Table of Contents

- [[Project Overview](https://chatgpt.com/c/68101022-a34c-8009-8a3c-571d5f7c0660#project-overview)](#project-overview)
- [[Setup Guide](https://chatgpt.com/c/Setup-Guide)](Setup-Guide)
- [[Architecture Overview](https://chatgpt.com/c/Architecture-Overview)](Architecture-Overview)
- [[Configuration Management](https://chatgpt.com/c/Configuration-Management)](Configuration-Management)
- [[User Controls & Forms](https://chatgpt.com/c/User-Controls-&-Forms)](User-Controls-&-Forms)
- [[Task List and Alerts System](https://chatgpt.com/c/Task-List-and-Alerts-System)](Task-List-and-Alerts-System)
- [[Report Processing Workflows](https://chatgpt.com/c/Report-Processing-Workflows)](Report-Processing-Workflows)
- [[Utilities and Reusable Helpers](https://chatgpt.com/c/Utilities-and-Reusable-Helpers)](Utilities-and-Reusable-Helpers)
- [[Testing and Dummy Data](https://chatgpt.com/c/Testing-and-Dummy-Data)](Testing-and-Dummy-Data)
- [[Coding Standards](https://chatgpt.com/c/Coding-Standards)](Coding-Standards)
- [[Future Enhancements](https://chatgpt.com/c/Future-Enhancements)](Future-Enhancements)

---

# Project Overview

EZLogger streamlines the forensic reporting workflow inside Microsoft Word by integrating:

- **Patient identification automation** (extraction of custom document properties).
- **Due date calculation** for critical Penal Code reports.
- **Custom Task Lists** to manage outstanding follow-ups.
- **Alerting system** based on patient or county-specific triggers.
- **Seamless integration** with SharePoint (via synced local folders).
- **Support for PDF conversion** and eventual metadata-driven document searching.

It maintains clean separation of concerns between UI, business logic, and data persistence using:
- Dedicated **Handlers** for form logic.
- Reusable **Helper modules**.
- **DTOs** for transferring structured data between logic and views.

Development adheres to a pragmatic semi-MVVM model customized for the constraints of VSTO.

---

# Developer Quick Facts

| Area | Approach |
|:-----|:---------|
| UI Hosting | WPF UserControls inside WinForms ElementHost |
| Core Language | VB.NET (.NET Framework 4.7.2) |
| Data Storage | Local SQLite database (for MVP), transitioning to SQL Server |
| Configuration | JSON files (`local_user_config.json`, `global_config.json`) |
| Office Integration | Word VSTO Add-in with Ribbon customizations |
| Git Repository | Private GitHub repo with potential for future Wiki/public expansion |

---

# Contribution Guidelines (WIP)

- Follow [[Coding Standards](https://chatgpt.com/c/Coding-Standards)](Coding-Standards) for naming, error handling, and documentation.
- Before editing Helpers or Handlers, check if the feature is already covered.
- Propose major design changes via GitHub Issues or Discussions first.

---

# See Also

- [[Configuration Management](https://chatgpt.com/c/Configuration-Management)](Configuration-Management)
- [[Task List and Alerts System](https://chatgpt.com/c/Task-List-and-Alerts-System)](Task-List-and-Alerts-System)
- [[Utilities and Reusable Helpers](https://chatgpt.com/c/Utilities-and-Reusable-Helpers)](Utilities-and-Reusable-Helpers)

> "Build for the analyst, debug for the developer, document for the future." 🚀

---

## Last Updated: April 28, 2025























































































