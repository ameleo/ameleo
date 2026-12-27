# Améléo

Améléo is an IT consultancy in Saint-Étienne, France. We set up and maintain infrastructure, networks
and security for small and mid-sized companies. Website: [ameleo.fr](https://ameleo.fr)

This account also hosts **qemu-dbus-webrtc**, a personal open-source project of Améléo's founder,
Mickaël Bourneuf: a remote desktop for QEMU/KVM virtual machines, streamed from the hypervisor host over
WebRTC to a web browser or a native client. Anyone can install it.

## Repositories

| Repository | Role | License |
| --- | --- | --- |
| [qemu-dbus-webrtc](https://github.com/ameleo/qemu-dbus-webrtc) | Server: agentless remote desktop and VM console for QEMU | MPL-2.0 |
| [qdw-web](https://github.com/ameleo/qdw-web) | Browser console | MPL-2.0 |
| [qdw-client](https://github.com/ameleo/qdw-client) | Native client for Windows, Linux and macOS | GPL-3.0 |
| [qdw-video](https://github.com/ameleo/qdw-video) | Low-latency desktop video encoding in Rust: AV1, HEVC and VP9 on VA-API | MPL-2.0 |
| [qdw-agent](https://github.com/ameleo/qdw-agent) | Optional guest agents for Windows and Linux: clipboard and consent | GPL-3.0 |
| [kvm-guest-drivers-windows](https://github.com/ameleo/kvm-guest-drivers-windows) | Fork of virtio-win with an extended viogpu display driver: multi-monitor, zero-copy scanout | BSD-3-Clause |

## Design principles

- **Nothing required in the guest.** Display, input, audio and USB devices go through QEMU's virtual
  hardware. The guest agent is optional.
- **No network path to the user.** The server reaches the VM's display on the host, so a guest in an
  isolated network, or without any network, is still usable remotely.
- **Least privilege.** The streaming server runs unprivileged, sandboxed and SELinux-confined. Behind a
  connection broker, the host has no inbound port.

Documentation: [ameleo.github.io/qemu-dbus-webrtc](https://ameleo.github.io/qemu-dbus-webrtc/).
To report a vulnerability, follow the [security policy](https://github.com/ameleo/qemu-dbus-webrtc/security/policy).
