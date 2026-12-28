# 👋 Hi, I'm Sai Venkat Chitturi
I build full-stack products, and I like working out how things run underneath: neural networks from scratch, game engines, online compilers, self-hosted servers, offline AI and systems under heavy load.

**Portfolio:** [geekmaster-portfolio.vercel.app](https://geekmaster-portfolio.vercel.app/) · **Email:** [saivenkat0306@gmail.com](mailto:saivenkat0306@gmail.com)

## At Work
I'm a fullstack software engineer on the gaming team at Entain India. Some of what I've worked on:

- **Route reuse.** Implemented route reuse in a shared Angular app, so players returning to a lobby get the page they left instead of waiting for it to be rebuilt. It preserves state across products, restores navigation and live content on return, and is covered by regression tests for the full leave-and-return journey.
- **Server-side rendering.** Implemented SSR in Angular and supported it across multiple product domains that share the same frontend. Players see a complete page before the browser takes over, and each domain's code runs correctly on both the server and the client through hydration.
- **Rescuing a legacy codebase.** I took the code behind our gaming tournaments, years of plain JavaScript and tech debt with no unit tests, and moved it to modular, zoneless, SSR-compatible Angular. It's in review now, and a teammate's early port gave it a head start.
- **Faster game startup.** Stopped content requests from blocking the launch screen, showed cached text first and shared duplicate requests. Games start loading about 1.5 seconds sooner.
- **Server-side tracking.** Wrote a relay that sends a copy of each page's tracking events to the backend, while the existing browser tracking carries on unchanged. Loading it is controlled by configuration, so it can be switched on without a code change.

## Web Platforms
### The Social Sound
Live ticket booking platform for concerts in Hyderabad, from checkout and PDF passes to QR scanning at the gate and an admin panel with analytics. Seat limits are enforced in the database, so a busy sale can't oversell.
- **Built with:** React, Express, Supabase (Postgres), Razorpay, Docker
- [thesocialsound.in](https://thesocialsound.in) (private repo)

---

### Tickd
Pay after verified delivery, for freelance web developers and their clients. The client tries the running app in a private, watermarked preview, then gets the exact source they approved once payment is confirmed. Every build runs on its own throwaway machine. Working prototype.
- **Built with:** TypeScript, Node, Supabase (Postgres), Cloudflare Workers and R2, AWS CodeBuild
- [tickd-web.trustymediator.workers.dev](https://tickd-web.trustymediator.workers.dev) (private repo)

## AI & Machine Learning
### Personal AI OS
Monitors how you use your computer, suggests improvements with a local LLM, and runs typed commands, like opening an app by its nickname. It fits the model to your GPU or CPU, and works completely offline.
- **Built with:** Python, llama.cpp, scikit-learn, SQLite
- [View Repo](https://github.com/GeekMaster117/Personal-AI-OS)

---

### Neural Network Framework
Neural networks from scratch, including the matrix maths, backpropagation and Adam optimiser. It started in college as a Python version, which I then rebuilt in C++. Trained and tested on the MNIST digit dataset with 95% accuracy.
- **Built with:** C++
- [View Repo](https://github.com/GeekMaster117/Neural-Network-Framework)

## Games & Graphics
### ASCII Engine
ASCII art and physics-based simulations on the command prompt, for games or data visualisations. It started as a freshman project and has grown a lot since. I used it to build Pong LAN Multiplayer, which you can play with friends on your network.
- **Built with:** C, Java
- [View Engine Repo](https://github.com/GeekMaster117/ASCII-Engine)
- [View Pong Repo](https://github.com/GeekMaster117/Pong-LAN-Multiplayer)

## Infrastructure
### Self-Hosted Minecraft Server
A server I run for my friends, which backs itself up to Google Drive. A pipeline verifies each new backup's checksum, opens an issue if one is missing or corrupted, and clears out old ones.
- **Built with:** AWS EC2, GitHub Actions, rclone
- Private repo

## Prototypes & Experiments
Smaller builds, each made to try out an idea or learn how something works.

| Project | What I was aiming for | What I did |
|---|---|---|
| **[Load Testing Lab](https://github.com/GeekMaster117/load-testing)** | Keep an API up when its database is the bottleneck | Added autoscaling, stale-while-refresh caching and crash-safe queued writes. It handled 1,000 virtual users in k6 with p95 under 500 ms and no failed requests |
| **[No AI Game](https://github.com/GeekMaster117/No-AI-Game)** | Build a browser game without any AI help | Wrote my own physics, canvas rendering, and a build step that strips development checks from production |
| **[Self-Generating Platformer](https://github.com/GeekMaster117/godot-experiment)** | Make a 3D world that builds itself as you explore | Generated platforms from a seed in Godot, so the same seed always gives the same world |
| **[OpenGL Renderer](https://github.com/GeekMaster117/Learn_OpenGL)** | Learn how graphics work at a low level | Wrote a small C++ renderer with one codebase for native and the browser |

## Where I Started
Projects from my college and learning days, all written without AI. I keep them as they were, to see how far I've come.

| Project | What it does | Built with |
|---|---|---|
| **[Online Compiler](https://github.com/GeekMaster117/WorkShare)** | Compiles and runs Java code on your own server, under a security policy you set | Java, Apache Tomcat |
| **[Face Recognition Attendance](https://github.com/GeekMaster117/Attendance-with-Face-Recognition)** | Registers faces, then marks attendance from the camera | Python, OpenCV |
| **[Find The Path](https://github.com/GeekMaster117/Find-The-Path)** | Uses a genetic algorithm to learn a route from one point to another | C |
| **Disaster Management Coordination** (private repo) | Shows disaster areas and refugee camps on a map, with live updates from admins. Built with a teammate | Angular, ASP.NET Core, SignalR |
| **PicDrop** (private repo) | Hosts your own image storage, with Google sign-in and images kept separate per user | Java, Spring Boot, React |

## Stats
<p align="center">
  <img src="https://leetcard.jacoblin.cool/saivenkat0306?ext=heatmap" alt="LeetCode stats" width="60%" />
</p>
