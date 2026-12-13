# Raedam · Parking, space by space

**A garage has ten open spaces. Which ten?** Raedam was a Portland startup building a way to answer that question. An ultrasonic sensor could tell when a car pulled in. A driver could start a session on a phone. Garage staff could see where the two didn’t line up.

[**Explore Raedam**](https://raedam-front-facing-website.web.app/) · [Try enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/) · [Read the wiki](https://github.com/raedamco/Front-Facing-Website/wiki)

[![A car arrives, the driver starts a session, and garage staff review the floor plan](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch the 45-second product tour](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md)

The film combines a sensor replay, the SwiftUI driver app and both browser dashboards. These rebuilt prototypes use simulated visits. You can explore the garage without an account.

| | | | |
|:---:|:---:|:---:|:---:|
| [![A car shortens the echo](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) | [![B12 on an iPhone](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![A sensor health check](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) |
| **[Detect](https://github.com/raedamco/Firmware)** · A car pulls in. The echo returns eight milliseconds sooner. | **[Park](https://github.com/raedamco/Apps)** · The driver checks B12 and starts the meter at $2 an hour. | **[Review](https://github.com/raedamco/Software)** · A nearby session expires, but the space is still occupied. | **[Maintain](https://github.com/raedamco/Admin-Website)** · A manager finds the two sensors with low batteries. |

## One minute on level two

Open [B12](https://theory-parking.web.app/?space=B12) and compare its paid session with [B14](https://theory-parking.web.app/?space=B14). Mark B14 reviewed. Four checks become three, but there are still 30 cars. A staff decision and a sensor reading mean different things.

## The original team

Omar Waked, co-founder and CEO, and Sean Krivonogoff, co-founder and COO, worked with Ryan Szto, Austin McKee and Ryan Dean Kirkpatrick on the hardware and software. [Portland State profiled Omar and the venture](https://insideportlandstate.pdx.edu/2021/02/24/portland-state-student-entrepreneur-creates-app-to-make-parking-easier/) and [covered Raedam at Demo Day](https://www.pdx.edu/news/cube-program-provides-launchpad-student-entrepreneurs).

[Architecture](https://github.com/raedamco/Front-Facing-Website/wiki/Architecture) · [Build and test locally](https://github.com/raedamco/Front-Facing-Website/wiki/Provisioning) · [What’s been verified](https://github.com/raedamco/Front-Facing-Website/wiki/Verification) · [Website source](https://github.com/raedamco/Front-Facing-Website)
