<!-- The banner is drawn by art/ in github.com/ZacharySF/ZacharySF. -->
<p align="center">
  <picture><source media="(max-width: 600px)" srcset="docs/assets/banner-phone.svg"><img src="docs/assets/banner.svg" width="100%" alt="Orion Mesh: how late is a command when video fills the air? A drone on a Raspberry Pi 4 and a ground station on a Raspberry Pi 3 are joined by a row of evenly spaced dots, the control messages, above a thick band of dithered video. Below, 45 bars in nine groups of five show the plan of the experiment, not its result: 45 runs, two minutes each, at 0, 1, 2, 4, 6, 8, 10, 12 and 15 Mbps of video."></picture>
</p>

<p align="center">
  A drone's video and its control messages share one radio.<br>
  This measures how late the messages get as the video gets heavier,<br>
  with two Raspberry Pis you can set up from two SD cards.
</p>

<p align="center">
  <a href="#the-experiment"><b>The experiment</b></a> ·
  <a href="#build-it">Build it</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#reading-the-numbers">Reading the numbers</a> ·
  <a href="#reference">Reference</a>
</p>

## What it is

If you fly something over Wi-Fi, two things share the air. The video is huge and can afford to be a little late. The commands are tiny and can't. Nobody hands you a chart of how much one hurts the other, so I built a small testbed to find out.

Two Raspberry Pis join a mesh. One plays the drone and one plays the ground station. The drone sends video and, 50 times a second, a small [ROS 2](https://docs.ros.org) control message, and the ground station writes down when each one arrives. Both SD card images come from **one Nix flake**, so the whole setup can be rebuilt from this repository.

**Where it stands:** the measurements and the analysis are done. I'm finishing the paper, and I'll add it here with the data.

## The experiment

Nine video bitrates, five runs at each, two minutes a run with half a minute between them. That's 45 runs, just under two hours.

<table>
  <tr><td><b>Video</b></td><td>H.264 at 0, 1, 2, 4, 6, 8, 10, 12 and 15 Mbps</td></tr>
  <tr><td><b>Control messages</b></td><td><code>TwistStamped</code>, 50 a second</td></tr>
  <tr><td><b>Radio</b></td><td>BATMAN-adv over IBSS Wi-Fi, drone to ground station, all on one channel</td></tr>
  <tr><td><b>ROS 2 runs on</b></td><td>CycloneDDS</td></tr>
  <tr><td><b>Measured</b></td><td>one-way delay (mean, median, p95, p99, worst, spread), missing messages and CPU</td></tr>
</table>

Each message carries the time it was sent and a number. The ground station compares that time with its own clock, so the two clocks have to agree. Chrony keeps them together, and I check the offset before every session.

<br>

## Build it

You need an `aarch64-linux` machine, or a Nix builder that can build for one.

**Do this first:** the public configuration locks the `ground` account. You can't reach an image built as it is over SSH, and the runs need SSH. A screen and keyboard get you a shell, but not `sudo`.

```bash
git clone https://github.com/ZacharySF/Orion-Mesh.git
cd Orion-Mesh

# Raspberry Pi 4, the drone
nix build .#nixosConfigurations.drone.config.system.build.sdImage -o result-drone

# Raspberry Pi 3, the ground station
nix build .#nixosConfigurations.ground.config.system.build.sdImage -o result-ground
```

The images land in `result-drone/sd-image/` and `result-ground/sd-image/`. Unpack each `.img.zst` and write the `.img` to a card with Raspberry Pi Imager.

<details>
<summary><b>What to add before you build</b></summary>

The public configuration locks the `ground` account with `hashedPassword = "!";`. Add access through a private Nix configuration before flashing an image you plan to operate remotely.

You will need to:

- add your SSH public key and a private password hash (`mesh-status` uses `sudo`, which asks for the password);
- keep private keys and password hashes out of this repository;
- build and boot the drone first, read its address from `mesh-status`, and put it in `ground.nix` before you build the ground station's image;
- provision the ground node with the matching private key and the drone's host key; and
- verify noninteractive SSH from ground to drone.

`orion-run_trial` uses `BatchMode=yes`, so a password prompt or unknown host key will stop the run.

The Wi-Fi adapters and drivers must support IBSS mode. The current services also expect the interface to be named `wlan0`.

</details>

<br>

## Run it

The mesh comes up by itself when the Pis boot. The runs don't, so there's time to check things.

**Check the link**, on either Pi:

```bash
mesh-status
sudo batctl n
ping <other-node-bat0-ip>
```

Each Pi works out its mesh address from its Wi-Fi card, so it's the same after every boot. `mesh-status` prints it, and that's the address the commands here ask for.

**Check the clocks**, on the ground station. If the offset isn't small enough for what you're measuring, stop here:

```bash
chronyc tracking
chronyc sources -v
```

**Then run one** from the ground station, or all of them:

```bash
orion-run_trial --drone <drone-bat0-ip> --bitrate 0 --trial 1         # no video
orion-run_trial --drone <drone-bat0-ip> --bitrate 4 --trial 2         # 4 Mbps of video
orion-run_batch --drone <drone-bat0-ip> --repeats 5 --cooldown 30     # the whole thing
```

<details>
<summary><b>What a run leaves behind</b></summary>

The batch runner creates `summary.csv`. Each trial directory contains:

- `trial_NNN_brX_results.json`: trial-level metrics
- `trial_NNN_brX_raw.csv`: sequence numbers and per-message latency
- `cpu.csv`: CPU samples
- `cpu_stdout.log`: CPU monitor output
- `sub_output.log`: subscriber output
- `video_rx.log`: ffmpeg receiver output for nonzero-bitrate trials

The publisher and transmitter logs stay on the drone at `/tmp/orion_control_pub.log` and `/tmp/orion_video_tx.log`. Baseline trials do not create a video receiver log.

</details>

<br>

## Reading the numbers

- The control messages go the same way as the video, from the drone to the ground station. Commands going up to a drone weren't measured.
- Their values are made up. They don't come from a flight controller.
- There are only two Pis, so this is about sharing one channel, not finding a route through a mesh.
- ROS 2 runs in its reliable mode, so a lost message is sent again and the wait counts as part of its delay.
- Missing messages are counted from gaps in the numbering. One lost before the first arrival or after the last doesn't show, and `packets_sent` is worked out from the numbers, not counted by the sender.
- `jitter_ms` is how much the delay spreads (its standard deviation), not the gap between arrivals.
- The bitrate is what the video encoder was asked for. The files don't record what the radio carried.
- The video is random noise, because a still test pattern compressed far below the bitrate it was set to.
- The sender starts a little before the receiver and runs just as long, so it also stops a little before.

<br>

## Reference

NixOS, ROS 2, Python and a few shell scripts. [MIT licensed](LICENSE).

<details>
<summary><b>Layout</b></summary>

| Path | Contents |
| --- | --- |
| `flake.nix` | flake outputs, role-specific images, and development shell |
| `pi-config.nix` | shared boot, mesh, addressing, SSH, and user configuration |
| `drone.nix` | drone-side Chrony reference configuration |
| `ground.nix` | ground-side clock synchronization configuration |
| `ros2.nix` | ROS 2, CycloneDDS, ffmpeg, Chrony, and benchmark packages |
| `bench.nix` | package definition for the Python nodes and shell scripts |
| `orion_bench/orion_bench/` | publisher, subscriber, QoS, and metrics code |
| `orion_bench/scripts/` | video, CPU logging, trial, and batch scripts |

</details>
