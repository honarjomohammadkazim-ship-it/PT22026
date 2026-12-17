# Week 15 verification

Tested on 17 December 2026 using Docker Desktop with Linux containers, Docker Engine 29.10.1, Compose 5.8.1 and Microsoft Edge. The five web applications responded with HTTP 200 on this computer. Nine containers reported healthy after a combined stop and start.

| Task | Action performed | Observed result |
| --- | --- | --- |
| 1 | Built, ran, listed, stopped and removed Nginx, then rebuilt and started a new container. Tested the navigation and copy button. | The replacement served the portfolio on 8081. The profile link copied successfully. |
| 2 | Installed WordPress and checked the published pages before and after a restart and after replacing both containers. | MySQL returned Home, Lake walk and Match day with identical content fingerprints each time. All three pages opened in Edge. |
| 3 | Tested student creation, listing, updates and deletion. Recreated both services with the named volume and retrieved the edited temporary student. | The edited data remained. Invalid years, duplicate records and an invalid form token were rejected. Two more fictional students entered through the browser remained after a restart. |
| 4 | Opened the profile while signed out of GitHub. | The public README and landscape illustration loaded. |
| 5 | Ran five unit tests in Docker, called the API, inspected logs and restarted the container. Changed weekly study time in the browser. | All tests passed. With 90% attendance, 84% coursework and a previous score of 72, the model returned 73.9 at 12 hours both before and after restart and 79.3 at 20 hours. |
| 6 | Created Prepare the class demo through the Nginx proxy, stopped all services, restarted them and requested the same task. Inspected logs and ran the API checks. | The complete record, including its ID, high priority and in-progress state, matched. Health, validation and CRUD tests passed. The task was visible in board and list views. |

The named volumes contain the local demonstration data. A new checkout generates the three WordPress pages, six sample students and seven sample tasks. Additional entries shown in the browser screenshots were created during testing. The model uses synthetic examples only.

## Reproduce the evidence

The website screenshots come from Edge on the mapped host ports. The profile screenshot shows the public GitHub README. Each `containers.png` is a screenshot of a browser report that displays live Docker CLI output and host HTTP checks. The reports show selected fields to keep private configuration out of the evidence.

Run these commands in `hon085/homework` with Docker Desktop running.

```powershell
python week15.py start
python -X utf8 docker_check.py
```

The second command uses only Python's standard library and the Docker CLI. For a new set of container report screenshots, run `python -X utf8 docker_check.py --capture` with the Python Playwright package and Microsoft Edge installed. This replaces the five local `containers.png` files. The per-project README files explain how to repeat each functional test.

## PowerShell troubleshooting

If a terminal cannot find `docker` on a per-user Windows installation, try the following command in that window and run `docker version` again.

```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\DockerDesktop\resources\bin;$env:Path"
```

For a missing Python command, try `py -3` instead of `python`. When Docker is still starting, wait until it reports the engine is running. Keep the Compose volumes and use the same configuration on later launches.
