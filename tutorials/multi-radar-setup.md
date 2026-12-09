# Equipment Setup for Multi-Radar Data Collection

*Zimeng Zhou · TI mmWave radar tutorials, Episode 2*

I wanted to control data collection from several TI mmWave radars with one PC and record the raw analog-to-digital converter (ADC) samples from each radar. In the TI setup I use, raw ADC capture requires a DCA1000EVM capture board for each radar. Each board receives samples from its radar over LVDS and streams them to the PC over Ethernet.

The difficulty appeared when I added a second radar. Both capture boards had the same factory IP address. My PC could communicate with either board on its own, but once both were on the same Ethernet network, it could no longer tell which board a capture command was meant for. It was a small configuration issue, but until I resolved it, I couldn’t use one PC to control the radars and record raw ADC samples from all of them. I wrote this tutorial to share the Ethernet setup that worked for me, in case you run into the same problem.

## 1. Ethernet Configuration {#ethernet-configuration}

Factory-configured DCA1000EVM boards share the same IP address, `192.168.33.180`, and the same Ethernet hardware (MAC) address. That works for a direct connection to one board. On a shared Ethernet network, the PC needs a distinct address for each board, and the switch needs a distinct MAC address to deliver packets to the right port.

The detail that helped me connect the dots was in TI’s capture-card and command-line guides. The command-line interface (CLI) uses one set of addresses to reach the board **now** and a second set to tell it which addresses to use **after a reset**. Those new settings are stored in the board’s nonvolatile memory (EEPROM). Here is how to configure the second board while leaving the first one at its factory settings.

### Start with one board connected

Disconnect the first capture board from Ethernet while programming the second. Set the PC’s capture interface to the static address `192.168.33.30` with subnet mask `255.255.255.0`. With the second board powered off, set SW2.5 to software configuration (toward pin 12) and SW2.6 to load Ethernet settings from EEPROM (toward pin 6). Power it on. A board with blank EEPROM uses the factory settings.

Make a copy of TI’s supplied CLI configuration file for each board. Call the second copy `board-b.json`. From the Windows CLI directory, read the FPGA version to confirm that this board responds at its current address.

```powershell
.\DCA1000EVM_CLI_Control.exe fpga_version board-b.json
```

### Give the second board its own address

The table shows one example on a shared Ethernet switch. Both boards send to the same PC at `192.168.33.30`. Each board has its own IP address, MAC address and pair of UDP ports. The separate data ports let the receiver distinguish the two ADC streams.

| Setting | Board A · factory settings | Board B · example settings |
| --- | --- | --- |
| Board IP address | `192.168.33.180` | `192.168.33.183` |
| Board MAC, in TI’s JSON notation | `12.34.56.78.90.12` | `02.00.00.00.00.02` |
| Configuration port | `4096` | `4090` |
| ADC data port | `4098` | `4092` |

In the `DCA1000Config` section of `board-b.json`, use the following values for the two Ethernet blocks. Keep the other settings from your TI configuration file. The `ethernetConfig` block addresses the board at its current settings so it can receive the write command. The `ethernetConfigUpdate` block contains the settings to save. In that block, `systemIPAddress` is the PC interface that will receive the samples.

```json
{
  "ethernetConfig": {
    "DCA1000IPAddress": "192.168.33.180",
    "DCA1000ConfigPort": 4096,
    "DCA1000DataPort": 4098
  },
  "ethernetConfigUpdate": {
    "systemIPAddress": "192.168.33.30",
    "DCA1000IPAddress": "192.168.33.183",
    "DCA1000MACAddress": "02.00.00.00.00.02",
    "DCA1000ConfigPort": 4090,
    "DCA1000DataPort": 4092
  }
}
```

Write the new configuration to EEPROM. Once the CLI reports success, press the FPGA reset button (SW7) or power-cycle the board to load the saved settings.

```powershell
.\DCA1000EVM_CLI_Control.exe eeprom board-b.json
```

![The FPGA reset button (SW7), circled at the lower edge of the DCA1000EVM. Board image adapted from Texas Instruments’ capture-card guide.](figures/dca1000-fpga-reset.jpg)

### Check that the PC can reach both boards

After the reset, update Board B’s **active** `ethernetConfig` block to `192.168.33.183`, configuration port `4090` and data port `4092`. Connect both boards to the switch. With Board A’s factory settings in `board-a.json`, run the version query once for each board.

```powershell
.\DCA1000EVM_CLI_Control.exe fpga_version board-a.json
.\DCA1000EVM_CLI_Control.exe fpga_version board-b.json
arp -a -N 192.168.33.30
```

Both version queries should return a reply. In the ARP table for the capture interface, look for `192.168.33.180` and `192.168.33.183` with different physical addresses. If Board B stops responding just after the reset, check its active `ethernetConfig` first. An EEPROM write can succeed while the CLI is still sending its next command to the old address.

### References

- Texas Instruments, [DCA1000EVM Data Capture Card User’s Guide](https://www.ti.com/lit/ug/spruij4a/spruij4a.pdf), sections 2.6 and 4. These sections identify the switch positions, reset button and factory Ethernet settings.
- Texas Instruments, [DCA1000EVM CLI Software User Guide](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/1023/TI_5F00_DCA1000EVM_5F00_CLI_5F00_Software_5F00_UserGuide.pdf), “Configure EEPROM” and “Read FPGA version.”
