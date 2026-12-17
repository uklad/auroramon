# Aurora Monitor

Aurora Monitor watches one or two Power-One / ABB **Aurora** solar inverters through a serial (RS-485) connection. It shows their output live, keeps a log of every day, and can send the readings to [PVOutput](https://pvoutput.org) and to Home Assistant over MQTT.

It's a desktop program for Linux and Windows, built with wxWidgets.

## What it does

- **Live readings:** total power, each input string's power, voltage and current, efficiency, temperature, and the energy totals (today, month, year, lifetime). Extra inverter readings, such as grid voltage and frequency, can be added.
- **Charts:** pages of graphs for the day, which can include the sun's elevation and the expected solar intensity. The power graphs scale themselves so that the day's peak power is level with the top of the sun's path. Days in the past can be shown too.
- **Energy histogram:** daily, smoothed, weekly and monthly totals for every year in the logs.
- **Alarms:** the inverter's state and alarm codes, with a log of alarms.
- **Inverter tools:** inverter information, setting its clock (including automatically, and when daylight saving changes), and retrieving its stored daily and 10 second energy data.
- **PVOutput:** live updates every 5, 10 or 15 minutes. Failed uploads are retried, and gaps from when the program wasn't running are filled from the inverter's stored data.
- **MQTT / Home Assistant:** publishes the readings with Home Assistant's MQTT discovery, so each inverter appears as a device with its sensors.

The full guide is built into the program: **Help → Help information**, or press **F1**. It's also in [help.html](help.html).

## Building on Linux

You need a C++ compiler and wxWidgets 3.1.5 or later (`wx-config --version` shows which you have). On Debian, Ubuntu and similar:

```sh
sudo apt install build-essential git libwxgtk3.2-dev
git clone https://github.com/uklad/auroramon.git
cd auroramon/src
make -j"$(nproc)"
./auroramon
```

On other distributions the wxWidgets package has another name, usually with `wxgtk` or `wxWidgets` in it. Ubuntu 22.04's default wxWidgets is too old.

### Optional extras

Run these from the `src` directory.

- **Serial port access:** add yourself to the `dialout` group, then log out and back in.

  ```sh
  sudo usermod -aG dialout "$USER"
  ```

- **Applications menu:** add a launcher and icon. Run it with `--uninstall` instead of the path to remove them.

  ```sh
  ../icons/install-desktop.sh "$PWD/auroramon"
  ```

### Updating

```sh
git pull
cd src
make -j"$(nproc)"
```

Restart the program afterwards. The help is built in, so it updates with the program.

## Windows

GitHub Actions builds a Windows version when it's started by hand. On the [Actions page](https://github.com/uklad/auroramon/actions), choose **Windows build**, then **Run workflow**. When it finishes, download the zip file from the run's Artifacts, unzip it, and run `auroramon.exe` from that folder, which also holds the libraries it needs. You need to be logged in to GitHub to download it, and GitHub deletes it after 90 days.

To build it yourself, in the [MSYS2](https://www.msys2.org) UCRT64 shell:

```sh
pacman -S make mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-wxwidgets3.2-msw
cd src
make WX_CONFIG=wx-config-3.2
```

## First run

1. **Settings → Setup:** the serial port (for example `/dev/ttyUSB0`, or `COM3` on Windows), the inverter's RS-485 address (usually 2), and the data directory (`~/aurora` by default). Leave the second address blank if you have one inverter.
2. **Settings → Location:** your longitude and latitude, as decimal degrees or degrees:minutes:seconds, with west and south negative. The sun's path, and so the scale of the power graphs, depends on these.
3. **Settings → Inverter:** whether to retrieve the inverter's stored data each morning, which fills PVOutput gaps, and how often to set its clock.
4. **Settings → PVOutput.org** and **Settings → MQTT (Home Assistant)**, if you use them. Both have a **Test connection** button.

On Linux the settings are saved in `~/.aurora`. It holds your PVOutput API key and MQTT password, so the program makes it readable only by you.

## Using it

| Key | Action |
| --- | --- |
| F1 | Help |
| F2 | Today's charts |
| F3 | Energy histogram |
| F4 | Inverter status and alarms |
| F11, Escape | Full screen on and off |
| `[` and `]` | Previous and next day |
| Ctrl+P, Ctrl+N | Previous and next day which has data |
| Page Up, Page Down | Previous and next chart page |
| Home, End | First and last chart page |
| Up, Down | Change the power scale |
| `<` and `>` | Change the time scale |
| Left, Right | Scroll |

Double-click or right-click a chart to see the values at that time. On the histogram, double-click a day to see its charts. **Settings → Charts** changes what each page shows.

## PVOutput

Enter your System Id and API Key in **Settings → PVOutput.org**, and choose how often to send live updates.

- **Test connection** checks the settings with PVOutput's read-only Get System service, because PVOutput has no test mode. It sends no readings, but it counts towards PVOutput's limit of 60 requests an hour. A read-only API key passes the test and then fails when uploading.
- **The status bar** shows the last result and how many readings are waiting, such as `PVOutput: failed at 08:25, 1 waiting`.
- **Failed uploads** are saved in `system/pvoutput_fail.txt` in the data directory, and retried about every 2 minutes, up to 30 at a time. Readings more than 13 days old are dropped, because PVOutput doesn't accept them.
- **Gaps** from when the program wasn't running are filled automatically. Tick **Settings → Inverter → Auto retrieve 5 minute energy data**. At the first reading of each day the program retrieves the inverter's 10 second data, which can take 20 minutes or more, and works out the missing 5 minute readings. The inverter only keeps about a day of generating time, so older gaps are filled from the saved day logs, up to PVOutput's 14 day limit. With two inverters, tick it for both, because PVOutput gets their total.

## MQTT and Home Assistant

The readings can be published to an MQTT broker, such as Home Assistant's Mosquitto add-on. Home Assistant's MQTT integration must already be set up; nothing else needs configuring there.

1. Open **Settings → MQTT (Home Assistant)**.
2. Enter the broker's address and port (usually 1883). For the Mosquitto add-on, the address is Home Assistant's.
3. Enter a user name and password the broker accepts, or leave them blank if it allows anonymous connections.
4. Press **Test connection**, then tick **Publish the readings to an MQTT broker** and press **OK**.

Each inverter appears in Home Assistant as a device called `Aurora inverter N`, where N is its address. With two inverters there's also an `Aurora Monitor total` device. The sensors are the power, each input's voltage, current and power, efficiency, temperature, peak power today, the energy totals, and any extra readings chosen in **Settings → Extra readings**.

An inverter shows as unavailable while it isn't responding, such as at night. Everything shows as unavailable when the program isn't running or has lost the broker. The status bar shows `MQTT: connected`, `connecting`, `off` or `failed at` a time, and the reason for a failure is in the message log. The program reconnects after 5 seconds, then less often, up to every 2 minutes.

The connection isn't encrypted, so use a broker on your own network.

All topics are retained. With the default prefix `auroramon`:

| Topic | Contents |
| --- | --- |
| `auroramon/status` | `online` or `offline`, also the last will |
| `auroramon/inverterN/state` | the inverter's readings, as JSON |
| `auroramon/inverterN/availability` | `online` or `offline`, whether the inverter is responding |
| `auroramon/total/state` | the totals, when there are two inverters |

The discovery configs are under `homeassistant/sensor/`, unless the discovery prefix is changed.

## Data files

Everything is kept in the data directory, as text files:

| Path | Contents |
| --- | --- |
| `yyyy/dA_yyyymmdd.txt` | each day's readings, every 10 seconds, for the inverter at address A |
| `yyyy/inverterN_A_yyyy.txt` | the energy totals at the end of each day |
| `yyyy_out/e5min_yyyymmdd.txt` | the 5 minute readings sent to PVOutput |
| `system/chartinfo` | the chart pages, from Settings → Charts |
| `system/message_log.txt` | the program's messages, also in Logs → Message log |
| `system/com_log.txt` | communication with the inverter, mainly retries and errors |
| `system/alarmsN_A.txt` | the inverter's alarms |

To move to another computer, copy `~/.aurora` and the data directory. If your user name is different, change the `data=` line in `~/.aurora`. Transfer `~/.aurora` securely, because it holds your passwords.

## Testing without an inverter

`tests/fake_inverter.py` simulates inverters on a pseudo-terminal (Linux). Run it with `--help` for its options. For example, this simulates an inverter at address 2 with 3 days of stored 10 second data:

```sh
python3 tests/fake_inverter.py --link /tmp/ttyAurora --addr 2 --history 3
```

Then set the serial port in **Settings → Setup** to `/tmp/ttyAurora`.

## Source code

| Path | Contents |
| --- | --- |
| `src/auroramonMain.cpp` | the main window, menus, and handling each reading |
| `src/comms.cpp` | the serial protocol, run in a separate thread |
| `src/chart.cpp`, `src/dates.cpp` | the charts, the histogram, and reading the day logs |
| `src/pvoutput.cpp`, `src/backfill.cpp` | uploading to PVOutput, and filling gaps |
| `src/mqtt.cpp` | the MQTT client and Home Assistant discovery |
| `src/sun.cpp` | the sun's position and solar intensity |
| `src/dialog.cpp`, `src/graphdialog.cpp` | the settings dialogs |
| `help.html` | the guide, built into the program by the Makefile |
| `docs/inverter-clock.md` | how the inverter's clock is kept right, including daylight saving |
| `tests/` | the inverter simulator, and tests run by the Windows build |

## History

Aurora Monitor was written by Jonathan Duddington, up to version 1.07 in 2013, and published on [SourceForge](https://sourceforge.net/projects/auroramonitor/). That version needs wxWidgets 2.8, which current Linux distributions no longer have. This repository carries it on: version 1.07 is the first commit, so `git diff` against it shows every change since. [README.txt](README.txt) lists the changes.

Thanks to Curt Blank's `aurora` program ([curtronics.com](http://www.curtronics.com/)), which showed how to talk to the inverters.

## Licence

GPL version 3 or later, see [License.txt](License.txt). The icon in `icons/` is original artwork under the same licence.
