<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:111827,100:0f766e&height=180&section=header&text=worklog-pocket&fontSize=38&fontColor=ffffff&animation=fadeIn" alt="Animated wave header"/></p>
<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=14B8A6&center=true&vCenter=true&width=720&lines=Track+focused+work+sessions;Keep+your+log+local+and+portable" alt="Animated typing title"/></p>
<p align="center"><img src="https://img.shields.io/github/license/CyberLoop-dev/worklog-pocket" alt="License"/> <img src="https://img.shields.io/github/languages/top/CyberLoop-dev/worklog-pocket" alt="Language"/> <img src="https://img.shields.io/github/stars/CyberLoop-dev/worklog-pocket?style=flat" alt="Stars"/> <img src="https://img.shields.io/github/last-commit/CyberLoop-dev/worklog-pocket" alt="Last commit"/></p>
<p align="center"><img src="assets/mark.svg" width="112" alt="Project mark"/></p>

# 🧭 Overview
A local-first work-session tracker with project labels, live timing, daily totals, and CSV or JSON export. Sessions are stored in the browser's localStorage on the current origin. There is no account, cloud sync, analytics, or external API.

# ✨ Features
- ⏱️ Start and stop a live work timer with a project label
- 📝 Attach a short note to each completed session
- 📅 See today's total time and a chronological session list
- 📤 Export the log as CSV or JSON
- 🔒 Keep session data in the browser on this device

# 🎬 Demo
Run `npm start`, enter a project name, and start a session. Stop it to save a record. No hosted demo is provided.

# 🚀 Quick Start
Requires Node.js 18+.
```bash
npm start
```
Open `http://localhost:4176`. Use the same browser and origin to see locally stored sessions.

# 🧰 Tech Stack
- 🟨 Browser JavaScript
- 🟩 Node.js built-in HTTP server
- 💾 localStorage for local persistence

# 🗂️ Folder Structure
```text
server.js          local static server
public/index.html  timer and session controls
public/styles.css  responsive styling
public/app.js      timer, storage, totals, exports
assets/mark.svg    custom project mark
```

# 🗺️ Roadmap
- [ ] Add weekly and project-level summaries
- [ ] Add editable session notes
- [ ] Add optional import with duplicate detection

# 🤝 Contributing
Issues and pull requests are welcome. Keep data local by default and document any persistence changes.

# 📄 License
MIT License. See [LICENSE](LICENSE).

<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,100:111827&height=100&section=footer" alt="Animated wave footer"/></p>
