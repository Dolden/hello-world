# Tacoma remote start from Home Assistant, no subscription

Toyota's app only allows remote start with a paid subscription, and that is
enforced on Toyota's servers. This skips the app: an ESP32 at home presses the
LOCK button on a spare key fob. It only works within the fob's normal range.

**Never start the truck in a garage, even with the door open. Exhaust contains
carbon monoxide.**

## 1. Test by hand first

Do this before buying anything, with the truck **parked outside**, in Park,
doors and hood closed, and the key out of the truck.

1. Press LOCK, press LOCK again, then hold LOCK for a few seconds.
2. If the engine starts, this project can work. Find how to stop it from the fob
   (your owner's manual has the steps). The config assumes holding LOCK stops it.
3. If it doesn't start, stop here. Fob start may be missing on your trim or may
   have ended with your Toyota trial. Pressing the button electronically won't
   change that. A dealer can tell you which from the VIN. The alternative is an
   aftermarket remote starter.

## 2. Parts

- ESP32 dev board and USB power supply
- 3.3 V reed relay module, or an optocoupler
- A spare fob that is **already programmed to the truck** and passes the test above

## 3. Wiring

- GPIO23 and GND go to the relay's or optocoupler's input. Use a series resistor
  (about 330 ohm) for a bare optocoupler.
- The output goes across the two contacts of the fob's LOCK button.
- Leave the fob on its own battery. Don't connect it to the ESP32 directly.

Keep the board well away from where the truck parks. A smart key close to the
truck can let anyone unlock and drive it.

## 4. Install

1. Add `tacoma-fob.yaml` to ESPHome. In ESPHome's secrets, set `wifi_ssid`,
   `wifi_password`, `tacoma_ota_password` and `tacoma_api_key`
   (make the key with `openssl rand -base64 32`).
2. Flash the board **before connecting the fob**. Press Start and check that the
   relay clicks twice, then holds.
3. Connect the fob, and add `dashboard-card.yaml` to a dashboard.

Start does nothing unless "Remote start allowed" is on. That switch turns off
after every start and every reboot. If the truck misses presses, adjust `tap`,
`gap` and `hold` at the top of the config.

There is no feedback: Home Assistant can't tell whether the engine started.

## Monitoring

- **Toyota account:** the [toyota_na](https://github.com/widewing/ha-toyota-na)
  integration doesn't mark fuel, range, odometer or tire pressure as needing the
  Remote subscription. Whether Toyota still sends them for your truck depends on
  your account. Doors and locks do need it.
- **OBD adapter:** a [WiCAN](https://meatpihq.github.io/wican-fw/home-assistant/integration_setup)
  reports to Home Assistant over your own Wi-Fi. Check that it supports the
  readings you want on a 2020 Tacoma, and turn on its sleep mode to protect the
  truck's battery.
