# WiZ Ambilight 💡🎬

**I turned a cheap WiZ smart bulb into an Ambilight-style backdrop.** While a movie plays, a Python script samples the colors at the edges of the video about 20 times a second and streams them to the bulb over the local network, so the wall behind the screen glows with the scene.

No hub, no cloud, no vendor app: just UDP packets on the LAN.

---

## How it works

```
 VLC window ──► hyprctl (find window) ──► grim (screenshot that region)
                                                │ PNG bytes
                                                ▼
                       Pillow + NumPy: average the outer edge pixels
                                                │
                       temporal smoothing → saturation/brightness boost
                                                │ RGB
                                                ▼
              UDP JSON to bulb:38899  {"method":"setPilot","params":{"r":…,"g":…,"b":…}}
```

1. **Find the video.** `hyprctl clients -j` lists the open windows in Hyprland, and the script picks the VLC window's position and size.
2. **Capture it.** `grim` (a Wayland-native screenshot tool) grabs just that region as PNG bytes.
3. **Pick a color.** The frame is downscaled to 80×45 and the script averages a 5-pixel border around it. Ambilight uses the edges rather than the whole frame, because the edges are what "spill" onto the wall.
4. **Make it look good.** An exponential moving average (`α = 0.75`) smooths out flicker between frames. Then the color goes RGB → HSV, saturation is boosted ×1.4 and brightness ×1.1, and back to RGB, because raw averages tend to look washed out on a bulb.
5. **Send it.** The color goes to the bulb as one UDP packet.

## The WiZ protocol

The community reverse-engineered WiZ bulbs, which made this possible. They listen on **UDP port 38899** on your LAN and accept plain JSON:

```json
{"method": "setPilot", "params": {"r": 255, "g": 0, "b": 0}}
```

No authentication and no handshake: one packet sets the color. `find_bulb.py` uses the same protocol to discover bulbs, by broadcasting `getPilot` to `255.255.255.255:38899` and listing every bulb that replies.

## Setup

**Requirements:** Linux on **Hyprland** (Wayland), **VLC**, `grim`, Python 3, and a WiZ color bulb on the same network.

```bash
git clone https://github.com/faizanfirdousi/wiz-ambilight
cd wiz-ambilight
pip install numpy pillow opencv-python

# 1. Find your bulb's IP
python3 find_bulb.py

# 2. Set BULB_IP at the top of ambilight.py, then:
python3 ambilight.py
```

Start a movie in VLC and the bulb follows the scene. The script waits for a VLC window and picks it up automatically. Press `Ctrl+C` to stop.

**Tuning** (in `ambilight.py`): `FPS` sets the sampling rate, the `alpha` in `smooth_color` sets responsiveness vs smoothness, and `sat_boost` / `val_boost` set how vivid the colors are.

## Ideas

- Support X11 and other Wayland compositors (e.g. using `xdotool` + `mss`)
- Drive several bulbs, one per screen edge, for a real multi-zone Ambilight
- Only send a packet when the color changes meaningfully, to cut network chatter
