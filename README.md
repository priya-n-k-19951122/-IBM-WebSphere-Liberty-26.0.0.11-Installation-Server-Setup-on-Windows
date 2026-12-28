# IBM WebSphere Liberty 26.0.0.11 Installation & Server Setup on Windows

This repository documents the end-to-end installation, JVM runtime troubleshooting, server provisioning, and verification of **IBM WebSphere Liberty 26.0.0.11 (Web Profile 8 + Java SE 8)** on **Windows**.

---

## Live Verification

![Welcome to WebSphere Liberty 26.0.0.11](images/websphere-liberty-welcome.png)

* **Local Endpoint:** `http://localhost:9080/`
* **Runtime:** IBM WebSphere Liberty `26.0.0.11` (Built on Open Liberty) with bundled IBM Java SE 8

---

## Environment & Configuration Inventory

| Component | Details |
| :--- | :--- |
| **Application Server** | IBM WebSphere Liberty `26.0.0.11` (Web Profile 8) |
| **Installation Package** | `wlp-webProfile8-java8-win-x86_64-26.0.0.11.zip` |
| **Installation Root** | `C:\IBM\wlp` |
| **Bundled JVM Path** | `C:\IBM\wlp\java\java` (IBM SDK, Java Technology Edition 8) |
| **Server Instance** | `defaultServer` (`C:\IBM\wlp\usr\servers\defaultServer`) |
| **Primary Configuration** | `C:\IBM\wlp\usr\servers\defaultServer\server.xml` |
| **Hot-Deployment Directory** | `C:\IBM\wlp\usr\servers\defaultServer\dropins\` |
| **HTTP / HTTPS Ports** | `9080` (HTTP) / `9443` (HTTPS) |

---

## Step-by-Step Installation & Setup Guide

### 1. Download & Extract WebSphere Liberty Bundle
1. Downloaded the **WebSphere Liberty 26.0.0.11 + Java SE 8 for Windows** (`wlp-webProfile8-java8-win-x86_64-26.0.0.11.zip`) archive from IBM Support.
2. Extracted the archive into a space-free directory path **`C:\IBM`**, creating the runtime directory **`C:\IBM\wlp`**.

### 2. Resolve `JAVA_HOME` Environment Override
During initial execution of `server.bat`, Windows referenced a stale system `JAVA_HOME` variable pointing to an external Desktop JDK path (`The JAVA_HOME environment variable is not defined correctly`).
* **Fix Applied:** Pointed `JAVA_HOME` directly to the bundled IBM Java 8 runtime inside the Liberty installation directory:
  ```cmd
  set JAVA_HOME=C:\IBM\wlp\java\java

  ### 4. Verify Server Endpoint
1. Opened **`http://localhost:9080/`** in Chrome.
2. Confirmed the **Welcome to Liberty — WebSphere Liberty 26.0.0.11** landing page loaded cleanly.

---

## Essential WebSphere Liberty Administration Commands

```cmd
# Start / Stop / Restart Server
server.bat start defaultServer
server.bat stop defaultServer
server.bat restart defaultServer



