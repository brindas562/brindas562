<div align="center">

# Hi, I'm Brinda 👋

### Full-Stack & Systems Developer · JavaScript, Python & C++

[![GitHub](https://img.shields.io/badge/BRINDAS562-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/brindas562)
[![Email](https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:brindas675@gmail.com)

🎓 Computer Science undergraduate @ PES University, Bengaluru &nbsp;·&nbsp; 💼 Open to software engineering internships & entry-level roles

</div>

## About Me

I like understanding how things work under the hood. My projects range from a storage engine and a distributed message broker built from scratch, to a role-based full-stack booking platform with logic pushed into the database, to browser-based 3D and computer-vision interfaces.

## Tech Stack

<div align="center">

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JAVASCRIPT-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![React](https://img.shields.io/badge/REACT-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/VITE-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/NODE.JS-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/EXPRESS-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Three.js](https://img.shields.io/badge/THREE.JS-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

![MySQL](https://img.shields.io/badge/MYSQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/REDIS-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![OpenCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Git](https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🗄️ [KV-Store](https://github.com/brindas562/KV-Store)
**Persistent key-value storage engine in C++17**

- Write-ahead log plus an in-memory table that flushes to sorted SSTables at 10,000 keys
- Per-SSTable Bloom filter (double hashing, 1% target false-positive rate) and sparse index to skip disk reads on misses
- Automatic compaction merges 10 SSTables into one and drops deleted keys
- TCP server (`SET` / `GET` / `DEL` / `STATS`) with reader-writer locking and background WAL group-commit
- 13-test suite covering crash recovery, compaction and a 50,000+ key dataset, all passing
- No external libraries

`C++17` `TCP` `Multithreading` `Bloom Filter` `SSTable`

</td>
<td width="50%" valign="top">

### 📨 [YAK: Yet Another Kafka](https://github.com/brindas562/yak-yet-another-kafka)
**Kafka-inspired distributed message broker**

- Leader election with a Redis lease (`SET NX EX`) and automatic failover when the leader stops renewing
- Synchronous replication: the leader commits only after the follower acknowledges
- High-water-mark semantics so consumers never read unreplicated messages
- Leader-aware producer and consumer that re-discover the leader on failure; consumer offsets checkpointed to disk
- Append-only log per broker, Redis run through Docker Compose

`Python` `FastAPI` `Redis` `Docker` `Distributed Systems`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎟️ [EventHub](https://github.com/brindas562/EventHub)
**Full-stack event booking & management platform**

- React 18 + Vite single-page app with 12 pages, animated with Framer Motion
- Express REST API with 20+ endpoints and role-based access for Users, Organizers and Admins
- Logic lives in the database: 3 triggers, 2 stored procedures, 3 functions and a view handle ticket availability, payment status and a booking audit log
- Organizer/Admin tools: analytics dashboard, event/ticket/venue management, CSV export and a guarded SQL console
- Built with a teammate as a DBMS course project

`React` `Vite` `Express` `MySQL` `Framer Motion`

</td>
<td width="50%" valign="top">

### 🖱️ [Virtualmouse](https://github.com/brindas562/Virtualmouse)
**Gesture-controlled mouse using a webcam**

- MediaPipe hand tracking drives the cursor with the index fingertip, with moving-average smoothing to reduce jitter
- Gestures for left click, right click, double click, screenshot, drag-and-drop (two-hand) and text selection
- Optional user identification from face landmarks, with profiles stored locally
- Tunable thresholds for gestures, smoothing and detection confidence

`Python` `OpenCV` `MediaPipe` `PyAutoGUI`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🧭 [KBC 3D Navigation](https://github.com/brindas562/KBC-3d-navigation)
**Browser-based 3D walkthrough**

- Three.js + WebGL viewer that loads a ~1 GB GLB model (tracked with Git LFS) and lets you explore it on foot
- WASD movement, sprint, vertical movement, arrow-key look and one-key switching between first- and third-person cameras
- Tuned for a heavy model: capped pixel ratio, shadows and antialiasing off, minimal lighting setup
- Plain JavaScript with no build step, so it runs from any static server

`Three.js` `WebGL` `JavaScript` `GLTF/GLB`

</td>
</tr>
</table>

## Let's Connect

I'm happy to talk about internships, entry-level roles, or anything involving systems, full-stack or 3D web work.

<div align="center">

[![Email](https://img.shields.io/badge/EMAIL_ME-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:brindas675@gmail.com)

</div>
