# ADB Connect

A simple, interactive bash script to manage Android Debug Bridge (ADB) wireless connections from your terminal.

## Features

- **Connect to device** - Wireless ADB connection
- **Pair with device** - Initial pairing setup
- **Show connected devices** - List all ADB devices
- **Disconnect devices** - Disconnect specific or all devices
- **Restart ADB server** - Kill and restart ADB
- **Update IP address** - Save and manage device IPs
- **Check device status** - Ping and connection verification
- **Color-coded interface** - Easy-to-read output

## Requirements

- ADB (Android Debug Bridge) installed
- Bash shell (Linux/macOS/WSL)
- Android device with Wireless Debugging enabled

## Installation

### Quick Install

```bash
# Download the script
curl -O https://raw.githubusercontent.com/vaibhav-arorra/adbconnect/main/adbconnect

# Make it executable
chmod +x adbconnect

# Move to PATH (choose one option below)
```

### Option A: User-only installation (Recommended)
```bash
mkdir -p ~/.local/bin
mv adbconnect ~/.local/bin/
```

Add to your `~/.bashrc` or `~/.zshrc`:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then reload:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

### Option B: System-wide installation
```bash
sudo mv adbconnect /usr/local/bin/
```

## Usage

Simply run:
```bash
adbconnect
```

You'll see an interactive menu with all available options:

```
📱 ADB Connect - Wireless ADB Management

Current IP: 192.168.xx.xxx

1) Connect to device
2) Pair with device
3) Show connected devices
4) Disconnect device
5) Disconnect all devices
6) Update IP address
7) Restart ADB server
8) Check device status
9) Exit

Choose an option [1-9]:
```

## Setting up Wireless Debugging on Android

1. Go to **Settings** → **Developer Options**
2. Enable **Wireless Debugging**
3. Tap on **Wireless Debugging**
4. For first-time pairing:
   - Tap **Pair device with pairing code**
   - Note the IP address, port, and pairing code
   - Use option 2 in adbconnect menu
5. For subsequent connections:
   - Note the port number shown
   - Use option 1 in adbconnect menu

## Configuration

The script stores your device IP in `~/.config/adbconnect/ip.conf`. You can update it anytime using option 6 in the menu.

## Troubleshooting

**Device unreachable?**
- Ensure both devices are on the same Wi-Fi network
- Check that Wireless Debugging is enabled
- Verify the IP address is correct (option 6)

**Connection fails?**
- Pair first if it's your first time (option 2)
- Restart ADB server (option 7)
- Check the port number matches what's shown on your device

**Command not found?**
- Ensure `~/.local/bin` is in your PATH
- Run `echo $PATH` to verify

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## License

MIT License - feel free to use and modify as needed.

## Author

Created with ❤️ for Android developers
