# Using the Makefile for Local AI Package

## Overview

This project includes a `Makefile` to simplify common tasks during development and operations.

| Target        | Description                                        | Example                                  |
| -------------- | -------------------------------------------------- | ---------------------------------------- |
| `make up`      | Start all services (Supabase + Local AI)           | `make up PROFILE=gpu-nvidia`             |
| `make down`    | Stop all services                                  | `make down`                              |
| `make pull`    | Pull latest images                                 | `make pull`                              |
| `make restart` | Restart all services                               | `make restart PROFILE=cpu`               |
| `make update`  | Pull latest images and restart services            | `make update PROFILE=gpu-nvidia`         |
| `make logs`    | View container logs                                | `make logs`                              |
| `make sync`    | Sync your local branch with upstream `main`        | `make sync`                              |
| `make pull-model` | Pull a model via Ollama                         | `make pull-model MODEL=llama3`           |

> **Note:** The `PROFILE` can be one of: `cpu`, `gpu-nvidia`, `gpu-amd`, or `none`. Default is `gpu-nvidia`.

---

## Installing `make`

### Windows

The easiest way is to install **Make for Windows**:

- **Option 1: Chocolatey**  
  ```bash
  choco install make
  ```

- **Option 2: Winget**  
  ```bash
  winget install GnuWin32.Make
  ```

- **Option 3: Manual Download**  
  - Download from [EzWinPorts Make](http://gnuwin32.sourceforge.net/packages/make.htm)
  - Add the `make.exe` to your system PATH.

- **Alternative:**  
  You can also use **WSL (Windows Subsystem for Linux)**, which comes with GNU `make` preinstalled in most distros.

### Linux

On most distros, install `make` with:

```bash
sudo apt update && sudo apt install make
# or
sudo yum install make
# or
sudo pacman -S make
```

### macOS

On macOS, install `make` via:

- **Xcode Command Line Tools** (recommended):
  ```bash
  xcode-select --install
  ```

- Or via **Homebrew**:
  ```bash
  brew install make
  ```

---

✅ After installing, you can verify your setup:

```bash
make --version
```

### 📋 Usage example:

```bash
make pull-model MODEL=llama3:latest
```

or

```bash
make pull-model MODEL=qwen2.5:7b-instruct-q4_K_M
```

✨ And it **just works**! ✨
