# Resource monitor

<img src="Document/screen.png" />

Shows the load, temperature and power of the CPU, GPU and memory, and sends them to SignalR clients.

It runs as administrator, because the sensors can not be read without it.

The temperature and power of the CPU are 0 or not available when [PawnIO](https://pawnio.eu/) is not installed.

Closing the window hides it. Use `Show` and `Exit` in the menu of the notification icon.

# SignalR

| Item | Value |
|:-|:-|
| Hub | `http://<address>:9980/monitor` |
| Method | `Receive` |

```json
{
  "cpuLoadTotal": 7.1,
  "cpuTemperaturePackage": 45.0,
  "cpuPowerPackage": 32.5,
  "gpuLoadCore": 12.0,
  "gpuLoadMemory": 3.0,
  "gpuTemperatureCore": 40.0,
  "gpuPowerPackage": null,
  "gpuMemoryLoad": 15.2,
  "memoryLoadPhysical": 66.8
}
```

Load is in %, temperature in ℃ and power in W. The value is `null` when the sensor is not available (it was `0` before).

The server listens on all interfaces without authentication. Use it only in a trusted network, or change `Kestrel:Endpoints:Http:Url` to `http://127.0.0.1:9980`.

# Configuration

| Key | Default | Description |
|:-|:-|:-|
| `Kestrel:Endpoints:Http:Url` | `http://*:9980` | Listen address |
| `Processor:EnableHub` | `true` | Send the values to SignalR clients |
| `Processor:EnableLog` | `false` | Write the values to the log |
| `Monitor:Interval` | `1000` | Update interval in milliseconds |

The log is written to `Log` in the application folder.
