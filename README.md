# NSSM
NSSM Download Non-Sucking Service Manager
<div align="center">

# ❖ NSSM — the Non-Sucking Service Manager ❖

**Lightweight, Reliable Windows Service Helper & Process Supervisor for Running Any Executable, Script, or Server App as a Native Background Service.**

*Zero-overhead Windows service wrapper with automatic crash recovery, stdout/stderr log rotation, environment variable injection, and both GUI & CLI management.*



</div>

---

## 🔍 Overview & Purpose

**NSSM (`the Non-Sucking Service Manager`)** is a fast, dependency-free **Windows service wrapper and process supervisor**. Designed for system administrators, DevOps engineers, and backend developers, it turns any standard console application, script, or web server (`Python`, `Node.js`, `Java JAR`, `Go`, `PowerShell`, `Nginx`, `Caddy`, `FFmpeg`) into a true native Windows Service that starts automatically at boot—even before user logon.

Unlike legacy wrappers such as `srvany.exe`, NSSM actively monitors the child process tree, gracefully shuts down applications on service stop, and automatically restarts crashed processes with configurable throttling.

---

## ✨ Key Capabilities & Features

* **🔄 Intelligent Process Monitoring & Auto-Recovery:** Continuously tracks the managed process and automatically restarts it upon unexpected exit or crash, with built-in restart throttling to prevent CPU boot-loops.
* **🛑 Graceful Shutdown & Child Process Cleanup:** Sends configurable termination signals (`Ctrl+C`, `WM_CLOSE`, `WM_QUIT`) before falling back to `TerminateProcess`, ensuring clean database flushes and zero orphaned child processes.
* **📄 Built-In `stdout` & `stderr` Log Rotation:** Redirects console output directly to log files with automatic rotation by file size, age, or service restart—no external logging daemons required.
* **🖥️ Interactive GUI Editor & Silent CLI:** Configure every service parameter through a clean tabbed dialog (`nssm install` / `nssm edit`) or script deployments headlessly via command-line arguments.
* **🌐 Custom Environment & Process Tuning:** Inject isolated environment variables (`AppEnvironmentExtra`), configure working directories, set CPU affinity, I/O priority, and custom service dependencies.
* **🎒 100% Portable & Single-Binary:** Zero external runtimes (no `.NET`, `Java`, or `VC++` redistributables needed)—just a single standalone executable (`win64\nssm.exe` or `win32\nssm.exe`).

---

## 💻 Essential Command-Line Reference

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

### ⚙️ Practical Automation Examples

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

---

## 🏷️ Keywords & Use Cases

`NSSM` • `Non-Sucking Service Manager` • `Windows Service Wrapper` • `Run EXE as Windows Service` • `Python Windows Service` • `Node.js Windows Service` • `Java JAR Windows Service` • `Process Supervisor Windows` • `srvany Alternative` • `Background Daemon Windows` • `Log Rotation Windows` • `DevOps Windows Automation`
