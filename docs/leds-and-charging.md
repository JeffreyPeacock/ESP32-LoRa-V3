# The two LEDs on a Heltec V3, and what the charger does

Moved out of `CLAUDE.md` on 2026-12-06. The headline stays there, because it is
a trap rather than a reference: **orange is the charger and is hardware, white is
the firmware on GPIO35.** Confusing them wastes time, because only one of them
says anything about software.

## The orange LED is the charger

The orange LED is driven by the **TP4054** lithium charger's open-drain `CHRG`
pin through a 330 ohm resistor. No GPIO is involved, and the ESP32 cannot affect
it.

It lights while the board charges, and **it goes out when the charge cycle
ends**. So orange for a few hours and then dark is a completed charge, not a
fault.

The schematic names the color explicitly. The reference designator is probably
`LED2`, but the drawing extracts poorly to text, so trust the color and not the
number.

## The charger restarts on any VBUS interruption

Observed 2026-08-27. The orange LED lit when an unrelated device was plugged
into the same powered hub. A momentary dip in the USB supply drops a bus-powered
board to its battery, and when USB returns the TP4054 starts a fresh top-up
cycle.

The trigger was never identified conclusively. **Read nothing into the LED
beyond "a charge cycle is running".**

## A steady LED is never the firmware

RNode animates the white LED and nothing else. Standby breathes. Not-ready
breathes faster. An error flashes.

Its only steady state is `led_indicate_console`, which is NeoPixel-only, and the
V3 has no NeoPixel. Both RX and TX map to `pin_led_rx = 35`. So a constant light
on this board is the charger talking, whatever firmware is loaded.
