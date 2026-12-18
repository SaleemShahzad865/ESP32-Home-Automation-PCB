# ESP32 home automation board

A Wi-Fi relay controller for switching household loads such as lighting and fans. The PCB combines an ESP32 development module, a regulated control supply and relay channels on one board.

![ESP32 home automation board PCB visualization](https://saleem-shahzad.vercel.app/uploads/1779345956325-gemini_generated_image_85ovav85ovav85ov-ea83e9ea.jpg)

## Board architecture

| Section | Design purpose |
| --- | --- |
| ESP32 | Receives commands over Wi-Fi and controls the relay channels. |
| Relay bank | Switches loads through relay contacts. Each channel has an LED status indicator. |
| Terminal blocks | Group the external power and load connections. |

## PCB layout

The KiCad layout separates the low-voltage control area from the switched power paths. The routing review focused on current paths, connector placement and spacing between the two areas.

> [!IMPORTANT]
> The 30 A figure refers to the relay specification in the portfolio. A continuous current rating for the assembled PCB has not been established here. The illustration is a design visualization, not evidence of load testing.

---

**Saleem Shahzad** · [Project gallery](https://saleem-shahzad.vercel.app/projects/3) · [Discuss a project](https://saleem-shahzad.vercel.app/#contact)
