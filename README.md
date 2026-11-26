# Xiaomi Cameras in Home Assistant with go2rtc

A practical guide to viewing Xiaomi cameras in Home Assistant through **go2rtc**, using the cameras' local video streams.

I set this up with three cameras: one **Xiaomi Smart Camera CW400** and two **Xiaomi Outdoor Camera AW200** units. All three streams are working in go2rtc and are displayed on a Home Assistant dashboard using the WebRTC Camera card.

The useful detail in this setup was `subtype=3`. It made the streams work for all three cameras in this particular installation. After applying the configuration below, all three cameras worked as expected; I did not encounter any further stream or dashboard issues.

## Tested setup

| Camera | go2rtc model identifier | Result |
| --- | --- | --- |
| Xiaomi Smart Camera CW400 | `isa.camera.hlc8a` | Working |
| Xiaomi Outdoor Camera AW200 | `isa.camera.hlc9a` | Working |
| Xiaomi Outdoor Camera AW200 (second unit) | `isa.camera.hlc9a` | Working |

This is a report of a working setup, not a claim that every Xiaomi camera or firmware version uses the same parameters.

## What you need

- Home Assistant.
- go2rtc running and accessible through its Web UI.
- Xiaomi cameras already added to the Xiaomi Home / Mi Home app.
- The [AlexxIT WebRTC integration](https://github.com/AlexxIT/WebRTC) installed in Home Assistant.

## 1. Sign in to Xiaomi from go2rtc

1. Open the go2rtc Web UI.
2. Choose **Add → Xiaomi**.
3. Sign in with the Xiaomi account used in the Xiaomi Home app.
4. Complete any verification code or CAPTCHA requested by Xiaomi.
5. Load the devices associated with the account.

The discovered devices are shown with their local IP address, device ID, model identifier and a generated `xiaomi://` source URL.

The URL has this general shape:

```text
xiaomi://<ACCOUNT_ID>:<REGION>@<CAMERA_IP>?did=<DEVICE_ID>&model=<MODEL>
```

Use the URL generated for each of your own cameras. The values above are placeholders, not credentials.

## 2. Add the cameras to the go2rtc configuration

The Xiaomi account section is created when you sign in. It contains an account ID and an authentication token. Keep the real values in your local configuration and never publish them.

Add one stream entry for each camera. This example uses the model identifiers from the tested setup and placeholder values for all account and device-specific information:

```yaml
xiaomi:
  "YOUR_XIAOMI_ACCOUNT_ID": "V1:YOUR_XIAOMI_TOKEN"

streams:
  xiaomi_cw400: "xiaomi://YOUR_XIAOMI_ACCOUNT_ID:YOUR_REGION@192.168.1.101?did=YOUR_CW400_DEVICE_ID&model=isa.camera.hlc8a&subtype=3"

  aw200:
    - "xiaomi://YOUR_XIAOMI_ACCOUNT_ID:YOUR_REGION@192.168.1.102?did=YOUR_FIRST_AW200_DEVICE_ID&model=isa.camera.hlc9a&subtype=3"

  aw200_sprat:
    - "xiaomi://YOUR_XIAOMI_ACCOUNT_ID:YOUR_REGION@192.168.1.103?did=YOUR_SECOND_AW200_DEVICE_ID&model=isa.camera.hlc9a&subtype=3"
```

You can choose different stream names. Just remember them, because Home Assistant will use those names to display the cameras.

A matching placeholder configuration is also available in [`examples/go2rtc.example.yaml`](examples/go2rtc.example.yaml).

## 3. Use `subtype=3` for the tested cameras

The important detail in this setup was adding:

```text
&subtype=3
```

to the end of each camera source URL.

With that parameter, the CW400 and both AW200 cameras streamed successfully in this installation. All three streams are working with the configuration shown above.

This is not a universal setting for every Xiaomi camera. go2rtc documents `subtype` as a stream-quality selector, with numeric values from `0` to `5` and aliases such as `auto`, `sd` and `hd`. The appropriate value can vary by camera model. If you have a different model, start with its default and try another value only if needed.

## 4. Add the cameras to the Home Assistant dashboard

Install the [AlexxIT WebRTC integration](https://github.com/AlexxIT/WebRTC), then add a **Manual** card to your Home Assistant dashboard for each stream.

For the CW400:

```yaml
type: custom:webrtc-camera
url: xiaomi_cw400
ui: true
muted: true
```

For the first AW200:

```yaml
type: custom:webrtc-camera
url: aw200
ui: true
muted: true
```

For the second AW200:

```yaml
type: custom:webrtc-camera
url: aw200_sprat
ui: true
muted: true
```

The `url` field is the **go2rtc stream name**, not the full `xiaomi://` source URL.

## 5. What happened with Xiaomi Home Sleep mode?

One behavior worth mentioning from this setup: after putting a camera into **Sleep** mode in the Xiaomi Home app, its live stream in Home Assistant continued to show changing, live video for more than ten minutes.

That is simply what I observed with these cameras and this configuration. It does not prove that Sleep leaves every camera function enabled, and it should not be treated as a privacy switch. Live streaming, motion detection and recording are separate behaviors and should be checked independently.

## Notes about the connection

- The camera connection used by go2rtc is local to the network.
- Internet access is still needed each time a connection to the camera is established so go2rtc can obtain the required Xiaomi encryption keys.
- Keep the go2rtc Web UI and camera streams restricted to trusted devices on your network. Do not expose the go2rtc Web UI directly to the public Internet.

## References

- [go2rtc – Xiaomi integration](https://github.com/AlexxIT/go2rtc/blob/master/internal/xiaomi/README.md)
- [go2rtc – project documentation](https://github.com/AlexxIT/go2rtc)
- [AlexxIT WebRTC – Home Assistant integration](https://github.com/AlexxIT/WebRTC)

---

*Tested with one Xiaomi Smart Camera CW400 and two Xiaomi Outdoor Camera AW200 cameras. All three streams were working in go2rtc and displayed successfully in Home Assistant at the time this guide was written.*
