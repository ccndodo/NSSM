# NSSM — the Non-Sucking Service Manager

Download latest version from Releases:       
https://github.com/nssmtek/NSSM/releases/tag/v2.24

NSSM (the Non-Sucking Service Manager) is a fast, dependency-free Windows service wrapper and process supervisor. Designed for system administrators, DevOps engineers, and backend developers, it turns any standard console application, script, or web server (`Python`, `Node.js`, `Java JAR`, `Go`, `PowerShell`, `Nginx`, `Caddy`, `FFmpeg`) into a true native Windows Service that starts automatically at boot—even before user logon.

Unlike legacy wrappers such as `srvany.exe`, NSSM actively monitors the child process tree, gracefully shuts down applications on service stop, and automatically restarts crashed processes with configurable throttling.

The primary purpose of this Windows service manager is to simplify the deployment and management of long-running processes. It supports executable files, command-line applications, scripts, and other programs that can operate as independent processes. NSSM handles service lifecycle operations, including installation, startup, shutdown, restart, and removal.

One of its key features is automatic process recovery. Administrators can configure application exit actions to determine what happens when a managed process terminates unexpectedly. Depending on the configuration, NSSM can restart the application, ignore its exit status, or stop the service. This functionality is particularly useful for maintaining the availability of background workers, monitoring agents, custom scripts, and internal server applications.

## **How to Install and Configure Windows Services Using NSSM**

NSSM allows administrators to register applications as Windows services without modifying their source code or implementing native Windows service functionality. The installation process starts by identifying the executable, its required arguments, and the working directory. These parameters determine how the application will run when Windows starts the service.

To install a service, open Command Prompt or PowerShell with administrator privileges and execute:

```
nssm install MyApplication
```

The graphical installation interface provides several configuration tabs. On the Application tab, specify the executable path, startup directory, and optional command-line arguments. For example, a Python background worker can be configured by selecting `python.exe` as the application and providing the script path as an argument.

The I/O tab allows administrators to redirect standard output and standard error to separate log files. This is useful for capturing application messages, diagnosing startup failures, and investigating runtime errors. The Shutdown tab controls how NSSM attempts to stop the managed process, while the Exit Actions tab defines the response to different application exit conditions.

Additional settings include environment variables, process priority, CPU affinity, and service dependencies. These options help integrate applications into existing Windows Server environments.

After configuring the parameters, NSSM registers the service with Windows. Administrators can then control it using standard service commands:

```
net start MyApplication
net stop MyApplication
```

The service can also be managed through the Windows Services console (`services.msc`). For automated deployments, NSSM supports command-line configuration, allowing service installation to be incorporated into PowerShell scripts, deployment pipelines, and server provisioning procedures.


## Key Capabilities & Features

* **Intelligent Process Monitoring & Auto-Recovery:** Continuously tracks the managed process and automatically restarts it upon unexpected exit or crash, with built-in restart throttling to prevent CPU boot-loops.
* **Graceful Shutdown & Child Process Cleanup:** Sends configurable termination signals (`Ctrl+C`, `WM_CLOSE`, `WM_QUIT`) before falling back to `TerminateProcess`, ensuring clean database flushes and zero orphaned child processes.
* **Built-In `stdout` & `stderr` Log Rotation:** Redirects console output directly to log files with automatic rotation by file size, age, or service restart—no external logging daemons required.
* **Interactive GUI Editor & Silent CLI:** Configure every service parameter through a clean tabbed dialog (`nssm install` / `nssm edit`) or script deployments headlessly via command-line arguments.
* **Advanced Environment & Process Configuration:** Supports custom environment variables (AppEnvironmentExtra), configurable working directories, CPU affinity, I/O prioritization, and flexible service dependency management.
* **100% Portable & Single-Binary:** Zero external runtimes (no `.NET`, `Java`, or `VC++` redistributables needed)—just a single standalone executable (`win64\nssm.exe` or `win32\nssm.exe`).


## Essential Command-Line Reference

Run `nssm.exe` from an elevated **Administrator** Command Prompt or PowerShell console:

| Command | Action |
| :--- | :--- |
| `nssm install <ServiceName>` | Opens the interactive GUI wizard to configure and install a new service. |
| `nssm install <ServiceName> <AppPath> [Args]` | Silently registers a new service directly from the command line. |
| `nssm edit <ServiceName>` | Opens the GUI configuration editor for an existing NSSM service. |
| `nssm start / stop / restart <ServiceName>` | Controls the runtime state of the Windows service. |
| `nssm status <ServiceName>` | Queries the current service status (`SERVICE_RUNNING`, `SERVICE_STOPPED`). |
| `nssm set <ServiceName> <Parameter> <Value>` | Modifies advanced settings (`AppDirectory`, `AppStdout`, `AppEnvironmentExtra`). |
| `nssm dump <ServiceName>` | Exports the complete service configuration as reproducible `nssm` CLI commands. |
| `nssm remove <ServiceName> confirm` | Cleanly stops and unregisters the Windows service without prompts. |

### Practical Automation Examples

```cmd
:: 1. Register a Python FastAPI / Uvicorn app as a Windows service
nssm.exe install MyPythonAPI "C:\Apps\venv\Scripts\python.exe" "-m uvicorn main:app --host 0.0.0.0 --port 8000"
nssm.exe set MyPythonAPI AppDirectory "C:\Apps\MyPythonAPI"
nssm.exe set MyPythonAPI AppStdout "C:\Apps\MyPythonAPI\logs\service.log"
nssm.exe set MyPythonAPI AppStderr "C:\Apps\MyPythonAPI\logs\error.log"
nssm.exe set MyPythonAPI AppRotateFiles 1
nssm.exe set MyPythonAPI AppRotateBytes 10485760
nssm.exe start MyPythonAPI

:: 2. Export an existing service configuration for backup or CI/CD deployment
nssm.exe dump MyPythonAPI > install_service.bat
```


## Keywords & Use Cases

`NSSM` • `Non-Sucking Service Manager` • `Windows Service Wrapper` • `Run EXE as Windows Service` • `Python Windows Service` • `Node.js Windows Service` • `Java JAR Windows Service` • `Process Supervisor Windows` • `srvany Alternative` • `Background Daemon Windows` • `Log Rotation Windows` • `DevOps Windows Automation`
