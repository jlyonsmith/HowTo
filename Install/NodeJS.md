The best way to install Node.js 24 LTS system-wide on Ubuntu is via the [NodeSource](https://github.com/nodesource) **APT repository**. Unlike `nvm` (which only installs Node for a single user) or Ubuntu’s default repository (which carries outdated versions), NodeSource integrates directly with `apt`. This makes `node`, `npm`, and `npx` available globally to all users, system services (like `systemd`), and cron jobs, while letting you manage security updates via standard system upgrades. 
### Step-by-Step Installation

- **Install prerequisites** (if `curl` isn't already installed): [1](https://www.youtube.com/watch?v=62KWEMLfK-E&vl=en), [2](https://rafftechnologies.com/learn/tutorials/install-nodejs-ubuntu-24-04)
    
```bash
sudo apt update && sudo apt install -y curl
```
    
-  **Add the NodeSource 24.x repository:**
    
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
```
    
> If you prefer not to pipe scripts directly to `bash`, you can download and inspect the script first before running it.

- **Install Node.js and npm:**
```bash
sudo apt install -y nodejs
```
    
> Do not add `npm` to this command—the NodeSource `nodejs` package already includes `npm` and `npx`, and installing Ubuntu's separate `npm` package will cause conflicts.

- **Verify the installation:**

```bash
node -v   # Should output v24.x.x
npm -v    # Should output 11.x.x
which node # Should output /usr/bin/node
```

### Important Caveat

- **Avoid mixing installation methods:** If you previously installed Node via `nvm` or `snap`, remove it or unload it from your shell profile before using NodeSource. Having multiple Node binaries on your system causes `PATH` conflicts where interactive shells use one version while background services use another. [1](https://www.centron.de/en/tutorials/upgrade-node-js-on-ubuntu-24-04-nvm-apt-binary-guide), [2](https://rafftechnologies.com/learn/tutorials/install-nodejs-ubuntu-24-04)
