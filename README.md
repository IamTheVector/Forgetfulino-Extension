# Forgetfulino Arduino IDE 2.x Extension

This repository contains the **source code and build project** for the Forgetfulino Arduino IDE 2.x extension.

- The **Arduino library** (installed via Library Manager) lives here:  
  `https://github.com/IamTheVector/Forgetfulino`
- The **compiled VSIX** that end‑users install is shipped inside that library, under:  
  `libraries/Forgetfulino/extensions/forgetfulino-arduino-ide-extension-<version>.vsix`

Use this repo if you want to **modify or rebuild** the extension.

## Development

From the repository root:

```bash
npm install
npm run compile
```

## Package as VSIX

From the repository root:

```bash
npm run package
```

This will produce a `.vsix` file in the repository folder.

## Install into Arduino IDE 2.x (manual, developer-level)

Arduino IDE 2.x can load VS Code extensions from your home directory.

- **Windows**: `%USERPROFILE%\.arduinoIDE\extensions`
- **macOS / Linux**: `~/.arduinoIDE/extensions`

Steps:

1. Create the folder if it doesn't exist.
2. Copy the generated `.vsix` into that folder.
3. Restart Arduino IDE.

If your Arduino IDE build does not load from `extensions/`, try `~/.arduinoIDE/plugins` instead.

## Install from the Forgetfulino library package (user-level)

If you are just **using** Forgetfulino, you don't need this repo:

1. Install the **Forgetfulino** library from Library Manager, or from:  
   `https://github.com/IamTheVector/Forgetfulino`
2. Inside that library folder you will find the packaged VSIX under `extensions/`.  
   Copy that file into your `.arduinoIDE/extensions/` folder and restart Arduino IDE.

