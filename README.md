# Bellum FPV: fly Bellum's drones with an EdgeTX radio

Fly the drones in **Bellum** with a RadioMaster TX16S (or another EdgeTX radio) instead of a gamepad. You get proportional sticks and throttle, free look on a switch, and a **kill switch** that cuts every input when you're back on foot.

![A TX16S running the BELLUM SIM model, flying the al-Zalaam drone in Bellum](images/al-zalaam-flight.webp)

*The al-Zalaam drone in flight, controlled by a TX16S.*

This is an unofficial community setup. It isn't made or supported by the Bellum developers.

> **Status:** tested on all three factions' drones (**al-Zalaam**, **SATYR** and the **Rangers**). The same layout works on all of them.

## How it works

```
EdgeTX radio (USB Joystick)  ->  x360ce + ViGEmBus  ->  virtual Xbox controller  ->  Bellum
```

- **Bellum only reads Xbox (XInput) controllers.** It can't see an RC radio directly.
- **The radio** runs a sim-only model, `BELLUM SIM`. It sends the sticks, two knobs and the switches over USB, and does the kill switch and free look itself.
- **x360ce** turns the radio into a virtual Xbox controller using the **ViGEmBus** driver. That driver-level virtual controller works alongside Easy Anti-Cheat. **Don't use x360ce's DLL / "Games" mode.**

## Controls (all factions)

| Radio | Function | Xbox control |
|---|---|---|
| Roll stick | roll | Left Stick X |
| Pitch stick | pitch | Left Stick Y |
| Throttle stick, above centre | thrust up | Right Trigger |
| Throttle stick, below centre | thrust down | Left Trigger |
| Yaw stick | yaw | Right Stick X |
| **SF** | **arm / kill switch** | (not sent to the game) |
| SC, +100 end | **free look** (hold) | D-pad Down |
| SC, -100 end | center camera | D-pad Left |
| SD, +100 end | look straight down | D-pad Right |
| SD, -100 end | center camera | D-pad Left |
| SE | toggle safe mode | Back |
| SG | toggle altitude hold | Right stick click |
| SH (spring button) | drop grenade (al-Zalaam; the SATYR has no drop) | A |
| SB, both ends | camera zoom (to be confirmed) | X / Y |
| SA | (spare) | LB |
| S1 knob | (spare) | axis 5, unmapped |
| S2 knob | (spare) | Right Stick Y |

### Kill switch (SF)

With **SF at its "disarmed" end (CH9 = -100)**, the radio holds every stick and knob at centre and every button released. Bellum then sees an idle controller.

**Flip it before you leave the drone.** On foot the triggers fire your weapon, so if you exit with the throttle above centre, your soldier starts shooting. If the drone ends on its own (strike, battery, shot down), flip SF right away.

### Free look (SC)

With SC at its **+100 end**, the radio:

- holds D-pad Down (Bellum's free-look button), and
- moves your **roll/pitch stick** onto the camera (Right Stick X/Y), while holding the drone's roll and pitch level.

Throttle and yaw keep working. Flip SC back to centre to fly normally, or to the other end to re-center the camera.

**Known limitation: free look is slow.** Bellum caps how fast the camera turns on a controller. This setup already sends full stick (100% on Right Stick X/Y), and changing Bellum's free-look sensitivity didn't speed it up in testing. Nothing on the radio or in x360ce can push past that.

## What you need

- An **EdgeTX 2.9+** radio. The included model is built for the **TX16S** (switches SA-SH, knobs S1/S2).
- **ViGEmBus**: https://github.com/nefarius/ViGEmBus/releases
- **x360ce 4.x**: https://github.com/x360ce/x360ce/releases

Download both from those official pages only.

## Setup

### 1. Radio

1. Connect the radio by USB and choose **USB Storage (SD)**.
2. Copy [`EdgeTX/MODELS/model_bellum_sim.yml`](EdgeTX/MODELS/model_bellum_sim.yml) into the SD card's `MODELS` folder. Rename it to an unused `modelNN.yml` if you like.
3. Copy [`EdgeTX/IMAGES/Bellum.png`](EdgeTX/IMAGES/Bellum.png) into the SD card's `IMAGES` folder.
4. Unplug, then select **BELLUM SIM** in the model list.
5. Check **Model Setup -> USB Joystick -> Mode** is **Classic**. Advanced mode broke the throttle axis in x360ce during testing.

The model's **RF module is OFF**, so it can't fly a real quad.

**Any stick mode (1-4) works.** The mode is a radio-wide setting, and the model uses the radio's roll/pitch/throttle/yaw sources, so the right stick lands on the right channel in every mode.

### 2. PC

1. Install **ViGEmBus** and reboot.
2. Put **x360ce** in its own folder, for example `C:\Tools\x360ce`. It saves its settings next to the `.exe`.
3. Plug the radio in and choose **USB Joystick (HID)**.
4. Start x360ce. On **Controller 1**, click **Add** and pick the radio.
5. Set the mapping from the table below, then click **Save**.
6. Leave x360ce running while you play. To start it with Windows, put a shortcut to it in `shell:startup`.

**If you replug the radio while x360ce is running, restart x360ce.** Otherwise the controller goes dead.

### x360ce mapping

| x360ce source | Radio channel | Xbox control |
|---|---|---|
| Axis 1 | CH1 roll | Left Stick X |
| Axis 2 | CH2 pitch | Left Stick Y |
| HAxis 3 | CH3 throttle, top half | Right Trigger |
| IHAxis 3 | CH3 throttle, bottom half | Left Trigger |
| Axis 4 | CH4 yaw / free-look X | Right Stick X |
| Axis 6 | CH6 S2 knob / free-look Y | Right Stick Y |
| Button 2 | CH10 SA | LB |
| Button 3 | CH11 SH | A |
| Button 4 | CH12 SC (+100) | D-pad Down |
| Button 5 | CH13 SB (+100) | X |
| Button 6 | CH14 SD (+100) | D-pad Right |
| Button 7 | CH15 SE | Back |
| Button 8 | CH16 SG | Right stick click |
| Button 9 | CH17 SB (-100) | Y |
| Button 10 | CH18 SC or SD (-100) | D-pad Left |

- Set both **trigger dead zones to about 10%**, so a centred throttle presses neither trigger. Leave the stick dead zones at 0.
- **Don't map button 1** (the kill switch).
- In Classic mode a channel reads as **pressed only above 0**. That's why the other end of a switch gets its own channel (CH17, CH18).
- [`x360ce/x360ce.PadSettings.reference.xml`](x360ce/x360ce.PadSettings.reference.xml) is the working mapping, for reference. Your device ID will differ, so set the mapping in x360ce's window rather than copying the file.

## Building it on another EdgeTX radio

The model file is made for the TX16S. On another radio, build the same channels yourself. What matters is **which channel** each control lands on, not which switch you use. Make a new model with the RF modules **OFF**.

**Mixes**

| Channel | Source | Notes |
|---|---|---|
| CH1 | Ail | roll |
| CH2 | Ele | pitch |
| CH3 | Thr | throttle |
| CH4 | Rud | yaw |
| CH4 | Ail, **Replace**, switch = free-look position | free-look X |
| CH5 | a knob | spare |
| CH6 | a knob | Right Stick Y |
| CH6 | Ele, **Replace**, switch = free-look position | free-look Y |
| CH7, CH8 | empty | |
| **CH9** | a 2-position switch | **kill switch**: the "safe" end must give **-100** |
| CH10-CH16 | one switch each | buttons 2-8 |
| CH17 | the CH13 switch, weight -100 | button 9 |
| CH18 | MAX weight -100, then MAX +100 **Replace** on each "center camera" switch position | button 10 |

**Logical switch:** L01 = `a<x`, V1 = CH9, V2 = 0.

**Special functions** (Override channel, enabled):

| Switch | Channels | Value |
|---|---|---|
| L01 | CH1-CH6 | 0 |
| L01 | CH10-CH18 | -100 |
| free-look position | CH1, CH2 | 0 |

Never override CH9 itself. Set **USB Joystick -> Mode: Classic**. Check it in the Channel Monitor: with the kill switch at -100, CH1-CH6 sit at 0 and CH10-CH18 at -100 whatever you move.

## Troubleshooting

- **Nothing moves:** check the kill switch (SF), then restart x360ce.
- **Throttle dead but the other sticks work:** the model is in Advanced USB mode. Switch it to **Classic**.
- **Drone slowly climbs or sinks:** the throttle isn't quite centred. Nudge it, or raise the trigger dead zone.
- **Soldier fires after leaving the drone:** flip the kill switch.
- **Buttons stopped working after changes in x360ce's window:** check the mapping is still there, then click Save.
