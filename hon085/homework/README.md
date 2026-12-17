# Week 15 • Docker and containerization

**Honarjo Mohammad Kazim** · Professional Training · Yunnan University · Fall 2026

Instructor Ahmed Zahir · Branch `hon085`

[Step-by-step PDF](Week%2015%20Guide.pdf) · [In Class Exercise](In%20Class%20Exercise/) · [Test results](Verification.md)

## Projects

| Deliverable | Open after startup | Evidence |
| --- | --- | --- |
| [Exercise 1 • Nginx portfolio](In%20Class%20Exercise/Exercise%201/) | [Port 8081](http://127.0.0.1:8081/) | [Screenshots](In%20Class%20Exercise/Exercise%201/screenshots/) |
| [Exercise 2 • WordPress and MySQL](In%20Class%20Exercise/Exercise%202/) | [Port 8082](http://127.0.0.1:8082/) | [Screenshots](In%20Class%20Exercise/Exercise%202/screenshots/) |
| [Exercise 3 • PHP student directory](In%20Class%20Exercise/Exercise%203/) | [Port 8083](http://127.0.0.1:8083/) | [Screenshots](In%20Class%20Exercise/Exercise%203/screenshots/) |
| [Exercise 4 • Profile source](In%20Class%20Exercise/Exercise%204/) | [Public GitHub profile](https://github.com/honarjomohammadkazim-ship-it) | [Screenshot](In%20Class%20Exercise/Exercise%204/screenshots/profile.png) |
| [Homework 5 • Studyline predictor](Homework%205/) | [Port 8085](http://127.0.0.1:8085/) | [Screenshots](Homework%205/screenshots/) |
| [Homework 6 • Daymark task board](Homework%206/) | [Port 8086](http://127.0.0.1:8086/) | [Screenshots](Homework%206/screenshots/) |

## Run together

Open Docker Desktop in Linux container mode. Open a terminal in this folder (`hon085/homework`). With Python 3.10 or newer, use the following commands. The first run downloads images and may take several minutes.

```powershell
python week15.py start
python -X utf8 docker_check.py
```

To stop the five applications without removing their data, run `python week15.py stop`. Repeat the start command to resume. The launcher reuses existing portfolio and predictor containers. To rebuild these after a source change, follow their individual READMEs. Each project also includes all commands to run it independently without the launcher.

The web ports are bound to this computer. The databases are internal to their Compose networks. Use fictional data only. Keep the named volumes for later demonstrations. Never commit private configuration, administrator passwords or database dumps.

## Earlier submissions

[Homework 3 • CV page](index.html) and [Homework 4 • PaletteLab](homework4.txt) remain in their original locations.
