# Raedam · Parking, space by space

**A garage has ten open spaces. Which ten?** Raedam was a Portland startup building a way to answer that question. An ultrasonic sensor could tell when a car pulled in. A driver could start a session on a phone. Garage staff could see where the two didn’t line up.

[**Explore Raedam**](https://raedam-front-facing-website.web.app/) · [Try enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/) · [Sensor lab](https://raedam-front-facing-website.web.app/lab/) · [Read the wiki](https://github.com/raedamco/Front-Facing-Website/wiki)

[![The garage, parking sensor, iPhone meter and staff dashboards](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch the two-minute product tour](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md) · [Captions](https://raedam-front-facing-website.web.app/media/raedam.srt)

At 2:18 on Friday, four spaces need a check. B14’s paid hour ended at two. Is the car still there? Follow an attendant from the review queue to the garage floor, then see why marking the space reviewed leaves the occupancy count at 30.

The film combines live-action footage, a [Phantom VIII photograph by Damian B Oh](https://raedam-front-facing-website.web.app/credits.txt) and captures of the rebuilt applications. The demos run independently with fictional parking sessions and sensor readings.

| | | | |
|:---:|:---:|:---:|:---:|
| [![Phantom VIII by Damian B Oh](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) | [![B12 on an iPhone](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![Occupancy across three floors](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) |
| **[Detect](https://github.com/raedamco/Firmware)** · Compare light, echo and paired readings. | **[Park](https://github.com/raedamco/Apps)** · The driver checks B12 and starts the meter at $2 an hour. | **[Review](https://github.com/raedamco/Software)** · A nearby session expires, but the space is still occupied. | **[Maintain](https://github.com/raedamco/Admin-Website)** · A manager finds the two sensors with low batteries. |

## How fast should a sensor scan?

[Experiment with five sensor setups](https://raedam-front-facing-website.web.app/lab/) or [work through the detection math](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md). The portable library includes seven sketches [compiled across 20 Arduino targets](https://github.com/raedamco/Firmware/blob/master/docs/boards.md). The calculated failure rates depend on simulated noise, timing and interference.

## One minute on level two

Open [B12](https://theory-parking.web.app/?space=B12) and compare its paid session with [B14](https://theory-parking.web.app/?space=B14). Mark B14 reviewed. Four checks become three, but there are still 30 cars. A staff decision and a sensor reading mean different things.

## The original team

| Original team | Role |
| --- | --- |
| Omar Waked | Co-founder & CEO |
| Sean Krivonogoff | Co-founder & COO |
| Aaron Price | Electrical Engineer |
| Anthony Bruno | Electrical Engineer |
| Ciera Maiava | Electrical Engineer |
| Dharshanika Selvakumar | Electrical Engineer |
| Miles Breslin | Hardware Engineer |
| Ryan Szto | Mechanical Engineer |
| Austin McKee | Software Engineer |
| Ryan Dean Kirkpatrick | Software Engineer |

[Portland State profiled Omar and the venture](https://insideportlandstate.pdx.edu/2021/02/24/portland-state-student-entrepreneur-creates-app-to-make-parking-easier/) and [covered Raedam at Demo Day](https://www.pdx.edu/news/cube-program-provides-launchpad-student-entrepreneurs).

[Architecture](https://github.com/raedamco/Front-Facing-Website/wiki/Architecture) · [Build and test locally](https://github.com/raedamco/Front-Facing-Website/wiki/Provisioning) · [What’s been verified](https://github.com/raedamco/Front-Facing-Website/wiki/Verification) · [Website source](https://github.com/raedamco/Front-Facing-Website)
