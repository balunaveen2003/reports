# RDK-B Access Point (Raspberry Pi 4) — Embedded Engineer Interview Questions

Based on: *RDK-B Raspberry Pi 4 Access Point Setup Guide* (Yocto Kirkstone).
Questions are grouped by the stages in the guide, roughly Junior → Senior in difficulty within each stage.

---

## Stage 1: RDK-B Architecture

1. What is RDK-B and what problem does it solve for broadband/router vendors compared to a vendor writing everything from scratch?
2. Walk me through the RDK-B layered architecture — where does HAL sit relative to CCSP components and the kernel?
3. In the wireless subsystem, how does a user-space tool like `hostapd` communicate down to the kernel driver? What's the role of `nl80211`/cfg80211?
4. Why does RDK-B abstract hardware behind a HAL layer instead of letting middleware talk to drivers directly?
5. (Senior) How would you port RDK-B's wireless stack to a chipset that only supports the older WEXT interface instead of nl80211?

## Stage 2: Build Host Requirements

6. Why does Yocto require a native Linux host instead of building inside a lightweight container with limited resources?
7. What host-side dependencies (disk space, RAM, CPU) most affect Yocto build time, and how would you diagnose a build that's abnormally slow?
8. What issues have you seen from building Yocto on an unsupported host OS/version?

## Stage 3: Cloning Yocto Source Repositories

9. What's the difference between the `poky` repo and a BSP meta-layer like `meta-raspberrypi`?
10. Why do we pin to a specific branch (e.g., `kirkstone`) instead of using `master`/`main` when cloning Yocto layers?
11. How do you resolve a situation where two meta-layers require incompatible versions of a shared dependency layer?

## Stage 4: Initializing the Build Environment

12. What does `source oe-init-build-env` actually do under the hood?
13. What's stored in `conf/local.conf` vs `conf/bblayers.conf`, and why are they separated?
14. If you `source` the init script twice in the same directory, what happens, and is it safe?

## Stage 5: Configuring the Raspberry Pi 4 Target

15. What does the `MACHINE` variable control in BitBake, and what breaks if it's set incorrectly for the hardware?
16. How would you find out which `MACHINE` values a given BSP layer supports?
17. (Senior) How would you add support for a brand-new/custom board that isn't in `meta-raspberrypi`?

## Stage 6: Adding Meta-Layers to BitBake

18. What does `bitbake-layers add-layer` do, and why can't you just edit `bblayers.conf` by hand and skip it? (You can — what's the tradeoff?)
19. What does `bitbake-layers show-layers` tell you, and how do you use it to debug a recipe not being found?
20. What happens when two layers provide a recipe with the same name but different versions — how does BitBake pick one?

## Stage 7: Adding Access Point Packages Before Build

21. Where do `IMAGE_INSTALL:append` and `CORE_IMAGE_EXTRA_INSTALL` differ, and when would you use one over the other?
22. Why does adding `wireless-tools` fail on Kirkstone, and why is `iw` the correct modern replacement? What's the underlying protocol change (ioctl vs netlink)?
23. How would you check whether a given recipe (e.g., `hostapd`) is available in your current layer set before adding it to the image?
24. (Senior) How do you add a package that only exists as a proprietary binary blob (no recipe) into a Yocto image?

## Stage 8: Executing the Yocto Image Build

25. What are the major stages BitBake goes through for a single recipe (fetch, unpack, patch, configure, compile, install, package)?
26. How would you speed up a Yocto build using shared state cache (`sstate-cache`) across machines or CI runs?
27. A build fails halfway through with a dependency error — what's your triage process?
28. (Senior) How does BitBake decide task ordering across recipes, and how would you debug a circular dependency?

## Stage 9: Verifying the Generated Target Image

29. What files typically appear in `tmp/deploy/images/<machine>/` and what does each one represent (`.wic`, `.ext4`, `.manifest`, etc.)?
30. How would you confirm a specific package (like `hostapd`) actually made it into the final rootfs, without flashing the image first?

## Stage 10: Decompressing the Image File

31. Why are Yocto images typically shipped compressed (e.g., `.bz2`), and what's the tradeoff of pre-decompressing vs streaming decompression during flashing?

## Stage 11–13: SD Card Detection, Unmounting, Flashing

32. How do you safely identify the correct block device before running `dd`, and what's your process to avoid overwriting the wrong disk?
33. Why must partitions be unmounted (not just the disk) before writing a raw image?
34. What's the difference between `dd`, `bmaptool`, and `balenaEtcher` for flashing embedded images, and when would you prefer `bmaptool` in production?
35. (Senior) How would you validate that a flashed image is bit-identical to the source image?

## Stage 14–15: Safe Removal & Booting

36. Why is `sync` necessary before ejecting a freshly flashed SD card?
37. If the Pi doesn't boot after flashing, what's your debugging order of operations (power, HDMI, serial console, SD card re-check)?

## Stage 16–17: Verifying Packages & Wireless Interface

38. How would you confirm `hostapd`/`dnsmasq` binaries are present and correctly linked on a minimal rootfs with no package manager?
39. If `wlan0` doesn't show up under `iw dev`, what layers of the stack would you check (device tree, kernel driver, firmware blob, regulatory domain)?
40. What's the role of firmware blobs for the Pi 4's wireless chip, and how does Yocto typically pull those in (license considerations)?

## Stage 18: Configuring WLAN IP Layer

41. Why use `ip addr add` over `ifconfig` in a modern embedded Linux image?
42. What's the difference between configuring the IP statically vs through a network manager like `systemd-networkd` in a production RDK-B image?

## Stage 19: hostapd Configuration

43. Walk through the key fields in a minimal `hostapd.conf` (`interface`, `driver`, `ssid`, `hw_mode`, `channel`, `wpa`, `wpa_passphrase`).
44. Why does WPA2/802.11 enforce an 8–63 character passphrase boundary? What happens internally (PBKDF2 to PSK) that explains this limit?
45. What's the practical difference between `driver=nl80211` and other hostapd driver backends?
46. (Senior) How would you configure hostapd for WPA3-SAE instead of WPA2-PSK, and what hardware/driver support does that require?

## Stage 20: dnsmasq DHCP Configuration

47. What do `dhcp-range`, `interface`, and `dhcp-option` typically configure in `dnsmasq.conf`?
48. Why back up the original config before replacing it rather than editing in place?
49. How does dnsmasq's lease file get structured, and how would you script a lease-expiry cleanup job?

## Stage 21–22: Launching hostapd & dnsmasq Daemons

50. What does `AP-ENABLED` in hostapd's log output actually confirm has happened at the driver level?
51. Why might port 53 already be in use on a fresh embedded image, and how do you find and safely resolve the conflicting process?
52. How would you convert these manual daemon launches into proper systemd services with correct start-order dependencies?

## Stage 23–26: Runtime Verification, Clients, Leases

53. What does `iw dev wlan0 info` report that confirms the interface is actually operating in AP mode vs managed mode?
54. How do you read `iw dev wlan0 station dump` output to diagnose weak signal vs authentication issues?
55. A client associates then immediately deauthenticates — what are the top 3 likely root causes, and how do you isolate which one it is?
56. How would you cross-reference dnsmasq leases with hostapd's associated station list to confirm a client got both L2 and L3 connectivity?

## Stage 27: Troubleshooting & Systems Thinking

57. AP works but clients have no internet — walk through enabling NAT/IP forwarding (`iptables`/`nftables`, `sysctl net.ipv4.ip_forward`) end to end.
58. How would you add persistent logging/telemetry so these failures are diagnosable remotely instead of only via serial console?
59. (Senior) Design a self-test / health-check script that runs at boot and reports AP subsystem status (interface up, hostapd running, DHCP leasing) to a log or WebPA-style endpoint.

---

## Version & Compatibility Questions
*(the guide doesn't pin exact versions — worth probing candidates on this explicitly)*

60. What Yocto release is "Kirkstone," and what's its LTS support window? Why does that matter for a product with a 5–10 year field life?
61. How do you determine which kernel version ships with a given Yocto release/BSP layer combination, and how would you override it?
62. If a customer requires a newer hostapd (for WPA3) than what Kirkstone's layer index provides, how would you bring in a newer recipe version safely (bbappend, own layer, version bump)?
63. How do you pin exact recipe versions (`PREFERRED_VERSION`) to avoid a routine `git pull` on a layer silently changing your build output?
64. What's RDK-B's own versioning/release cadence, and how does it track against upstream Yocto LTS releases?
65. How would you reproduce an exact historical build (same kernel, same hostapd, same dnsmasq versions) six months later for a bug regression test?

## Topics This Guide Doesn't Cover — Worth Asking About
*(gaps a strong embedded candidate should be able to speak to even though they're absent from the document)*

- **Security hardening**: WPA3/SAE, rogue AP detection, disabling WPS, firewall/NAT rules, secure boot, filesystem read-only rootfs for production.
- **RDK-B middleware specifics**: CCSP component model, TR-069/TR-181 data model, WebPA for remote management — how AP config here would map to those in a real RDK-B gateway rather than a manual `hostapd.conf`.
- **OTA / firmware updates**: A/B partitioning, RDK-B's update mechanisms, rollback strategy if an update bricks the AP.
- **Init system & service supervision**: systemd unit files with proper `Requires=`/`After=` ordering, watchdog integration, automatic restart on crash.
- **Debugging toolchain**: cross-gdb, `strace`/`ltrace` on target, kernel `dmesg`/`journalctl` triage, JTAG/serial console bring-up.
- **RF/regulatory**: channel selection, DFS, country/regulatory domain settings, coexistence with Bluetooth on the same radio.
- **Filesystem/storage**: read-only vs read-write rootfs tradeoffs, overlay filesystems, wear leveling on flash storage vs SD card.
- **Testing/CI**: how they'd unit-test recipes, set up a Yocto CI pipeline, or automate flashing + smoke tests in a hardware lab.
- **Licensing**: GPL implications of bundling closed firmware blobs, and how Yocto's license-manifest tooling tracks this.
- **Multi-AP/mesh scenarios**: multiple SSIDs on one radio, VLAN tagging, guest network isolation — realistic asks beyond this single-SSID setup.

---

### Suggested Interview Structure
- **Junior (0–2 yrs)**: Stages 1–4, 9–18 conceptual questions; version questions 60–61.
- **Mid (2–5 yrs)**: Add Stages 5–8, 19–26; version questions 62–64; pick 2–3 "gap" topics.
- **Senior (5+ yrs)**: All senior-tagged questions, Stage 27 design question, version question 65, and a deep-dive on 2 gap topics of the interviewer's choice.
