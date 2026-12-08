# Meshgul

Turn devices on the same Wi-Fi network into a local Python computing mesh. Run a script on your own device, send it to a Worker, or distribute supported mathematical tasks across connected Workers.

**[Download the Android APK](https://github.com/UndrDsk0M/Meshgul/releases/latest)**

## What it does

- **Local, Remote and Distributed execution:** choose where your Python script runs.
- **Nearby device discovery:** find a Host on your Wi-Fi network or hotspot, then opt in as a Worker.
- **Python file import:** open and review a self-contained `.py` script before running it.
- **Offline AI prompts:** the bundled Qwen3.5 2B model helps generate small Python programs. Review the generated code before choosing Run.
- **Task activity and results:** inspect execution status, timing and returned answers.

Distributed mode splits a supported subset of mathematical expressions into tasks. It does not automatically parallelize arbitrary Python programs. Speed depends on the workload, devices and network.

## Screenshots

### Nodes and Python dispatch

<p>
  <img src="docs/images/nodes.png" alt="Meshgul mobile Nodes screen with Host selection and local network discovery" width="300" />
  <img src="docs/images/dispatch.png" alt="Meshgul mobile Dispatch screen with Python editor and Run control" width="300" />
</p>

### AI coding workspace

The desktop interface uses the same Host and Worker workflow. This screenshot shows the AI prompt workspace in a development build.

![Meshgul desktop AI coding workspace with bundled model information and a prompt editor](docs/images/ai-workspace.png)

## Install on Android

1. Open [Releases](https://github.com/UndrDsk0M/Meshgul/releases/latest) and download `meshgul-arm64-release.apk`.
2. Open the APK on your Android device and allow installation from that source if Android asks.
3. Launch Meshgul.

The published APK targets **ARM64 Android devices running Android 7.0 or later**. It is approximately **1.4 GB** because it includes the offline AI model. Allow additional space for installation and model use. This is a demonstration build signed with the project's development signing configuration, not a Play Store release.

The release includes a SHA-256 checksum. To check the download on Linux:

```sh
sha256sum meshgul-arm64-release.apk
```

Compare the result with the hash in `meshgul-arm64-release.apk.sha256`.

## Start a local mesh

1. Connect the devices to the same trusted Wi-Fi network or hotspot and keep Meshgul open.
2. On one device, open **Nodes** and choose **Use this device as Host**.
3. On the other devices, choose the Host from **Nearby Hosts** and enable Worker computation.
4. On the Host, open **Dispatch**, enter or import a Python script, choose the execution mode, then press **Run**.

Try this expression first. The expected answer is `91`:

```python
sum(x ** 2 for x in range(1, 7))
```

Local execution works without a network. Remote and Distributed modes require connected Workers. If discovery fails, check that the network permits devices to communicate; manual joining is available as a fallback in the app.

## Execution limits

Use Meshgul with trusted devices and scripts: Python execution is not sandboxed, and local discovery and communication are unauthenticated. **Stop** cancels further scheduling and discards cancelled results; it does not terminate Python code already running on a Worker.

Worker earnings shown in the app are session estimates, not payments. No energy savings or guaranteed speedup are claimed.

## About this repository

This repository currently contains the Android release download, this guide and screenshots. Application source code and build instructions are not included here.

## License

This project is licensed under the [MIT License](LICENSE).
