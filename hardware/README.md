# Hardware, construction and indoor test setup

The project uses a **six-element tape-measure Yagi** on an approximately **66 cm nonmetallic boom**, connected to an **ADALM-Pluto SDR** through coax and a BNC-to-SMA adapter. The separate reference transmitter is an **Arduino UNO R4 WiFi + CC1101**.

![Constructed antenna](images/yagi-assembled-floor.jpg)

See [original 440 MHz antenna geometry and design attribution](antenna-design.md) and the [photographic build record](build-process.md). Predicted gain/beamwidth on the original design sheet are **not experimental results**.

## Original construction imagery

- [Front](images/yagi-front-view.jpg), [reverse](images/yagi-reverse-view.jpg), [upright](images/yagi-assembled-upright.jpg), [floor](images/yagi-assembled-floor.jpg).
- [Driven-element feed](images/driven-element-feed.jpg), [PlutoSDR connection](images/plutosdr-connection.jpg), [supplied design screenshot](images/original-yagi-design.jpg).

## November 25 indoor measurement photography

![Manual angular measurement setup](photos/IMG_9507.jpeg)

The [`photos/`](photos/) folder preserves additional Arduino/CC1101 jumper wiring, antenna/transmitter arrangements, and the marked circular floor reference (including `IMG_9502(1).jpeg` and `IMG_9507.jpeg`). The antenna was **hand-positioned**, not mounted on a precision rotary fixture. Furniture, floor reflection, a nearby Christmas tree, coax routing and operator proximity could change measured power; no single cause has been proven.

## VNA matching and impedance measurement photographs

The repository includes photographed VNA traces and Smith-chart measurements. The additional user-supplied photos `IMG_9321(1).jpeg` and `IMG_9315(1).jpeg` were reviewed separately; the repository already contains an `IMG_9321.JPG` image, but the exact uploaded `IMG_9315(1).jpeg` file is not yet present. Keep the supplied source images rather than treating different photos as duplicate measurements.

Existing VNA evidence includes:

![VNA multi-trace display showing frequency-dependent antenna response](images/IMG_9317.JPG)

*Figure — VNA measurement display, including frequency-dependent traces and Smith-chart visualization. The photographed screen has glare, so the displayed marker values should not be treated as reliably transcribed numerical results.*

![VNA Smith-chart and response detail](images/IMG_9318.JPG)

*Figure — Additional VNA display photographed during antenna matching checks. This is evidence that network-analyzer inspection was performed, not proof of a particular calibrated S11 minimum or measured antenna gain.*

[Additional VNA photo already in the repository](images/IMG_9321.JPG). The extra `IMG_9315(1).jpeg` remains to be uploaded if a complete photo record is desired.

### Reported 432.0 MHz impedance marker and calculated match

The operator later transcribed the following numbers from the VNA display. These values are **reported**, not independently verified from a machine-readable VNA export:

| Quantity | Value | Basis |
|---|---:|---|
| Marker frequency | **432.0 MHz** | User-reported VNA reading |
| Series resistance, R | **45.8 Ω** | User-reported, assuming series-R display |
| Series reactance, X | **−13.2 Ω** | User-reported, assuming series-X display |
| Complex feed impedance | **45.8 − j13.2 Ω** | Interpreted from R and X |
| Reference impedance | **50 Ω** | Assumed VNA port/system impedance |
| Reflection-coefficient magnitude, \|Γ\| | **0.1432** | Calculated |
| S11 magnitude (log) | **-16.88 dB** | Calculated, 20 log10(\|Γ\|) |
| Return loss | **16.88 dB** | Calculated, −S11(dB) |
| VSWR | **1.33:1** | Calculated |
| Reflected-power fraction | **2.05%** | Calculated, 100\|Γ\|² |

The calculations use **Γ = (Z − Z₀)/(Z + Z₀)** with **Z = 45.8 − j13.2 Ω** and **Z₀ = 50 Ω**. The negative reactance indicates a **capacitive** component at the reported frequency. The resulting ~1.33:1 VSWR is a favorable *matching estimate* for a 50 Ω system at **432.0 MHz**, provided the underlying readings and calibration are correct. It does **not** establish antenna radiation efficiency, radiated power or gain.

**Outstanding verification:** The earlier separately reported “S11 = 1.33 dB” is inconsistent with this complex impedance if interpreted literally as S11(dB); it may have been a VSWR readout. Confirm which VNA trace/marker was being read, whether the analyzer was calibrated (open/short/load), the cable/feed reference plane, and ideally save a labeled marker screenshot or Touchstone `.s1p` file. A good match at 432 MHz does not establish a good match at all other frequencies.

**Measurement interpretation:** The screen photographs show antenna impedance/matching characterization work, but the photos by themselves do not independently establish a precise S11, return-loss, VSWR, feed impedance or resonance frequency without legible marker readouts, instrument settings/calibration, and preferably exported VNA data (such as Touchstone `.s1p`). The antenna's supplied **440 MHz design frequency** must be distinguished from the CC1101 reference experiment near **433.92 MHz**. No gain or beamwidth measurement is implied by a VNA impedance plot.

**Electrical caution:** Arduino UNO R4 WiFi outputs 5-V logic; CC1101 digital I/O uses 3.3-V levels. Verify correct power supply and safe level translation rather than assuming electrically compatible interfaces because SPI worked.

[Reference-transmitter firmware](../firmware/cc1101_reference_transmitter/README.md)
