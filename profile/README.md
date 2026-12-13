# Raedam · Parking, space by space

**Where should you park for a meeting at Portland State?** Raedam was a Portland startup that set out to help drivers decide before leaving home. A driver could compare rates and walking times, then find an open space by the stairs. Garage staff could see where the sensor readings and paid sessions disagreed.

[**Explore Raedam**](https://raedam-front-facing-website.web.app/) · [Try enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/) · [Sensor lab](https://raedam-front-facing-website.web.app/lab/) · [Read the wiki](https://github.com/raedamco/Front-Facing-Website/wiki)

[![Finding B12, from the iPhone garage finder to the office dashboards](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch Finding B12 (1:13)](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md) · [Captions](https://raedam-front-facing-website.web.app/media/raedam.srt)

The closest garage is a four-minute walk and costs $3.50 an hour. Riverplace is eight minutes away on foot, has 36 openings and costs $2 an hour. Follow the driver to B12 on Level 2, then see why the office has just four spaces to check among 30 occupied.

[Finding B12](https://raedam-front-facing-website.web.app/media/raedam.mp4) combines [licensed footage](https://raedam-front-facing-website.web.app/credits.txt) with an iOS Simulator recording and staff dashboard captures. The demos use independent sample records. A 45-minute visit ends with a $1.50 receipt and no real charge.

| | | | |
|:---:|:---:|:---:|:---:|
| [![B12 on an iPhone](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![Occupancy across three floors](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![Sensor demonstration](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) |
| **[Park](https://github.com/raedamco/Apps)** · Compare prices and choose a space on the floor plan. | **[Manage](https://github.com/raedamco/Admin-Website)** · Find the floor with 19 openings or check a sensor battery. | **[Review](https://github.com/raedamco/Software)** · A space remains occupied after its session ends. | **[Detect](https://github.com/raedamco/Firmware)** · Compare light, echo and paired readings. |

## Would the sensor catch a ten-minute stop?

In the [editable sensor lab](https://raedam-front-facing-website.web.app/lab/), try **Quick stop** with three matching scans. At one-minute intervals, ideal readings confirm occupancy in two to three minutes. At five-minute intervals, the third reading usually comes after the driver has left. Adjust the hourly rate and unpaid share to see how much of that delay could affect receipts.

[Compare five sensor setups](https://raedam-front-facing-website.web.app/lab/#technical) or [work through the detection math](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md). The portable library includes seven sketches [compiled across 20 Arduino targets](https://github.com/raedamco/Firmware/blob/master/docs/boards.md).

## One minute on level two

Open [B12](https://theory-parking.web.app/?space=B12) and compare its paid session with [B14](https://theory-parking.web.app/?space=B14). Mark B14 reviewed. The queue falls from four to three. All 30 spaces remain occupied because reviewing a record leaves the sensor reading unchanged.

## The original team

Omar Waked spent [half an hour searching for parking](https://www.pdx.edu/news/cube-program-provides-launchpad-student-entrepreneurs) at Portland State. He got to his [chemistry final late and nearly missed it](https://insideportlandstate.pdx.edu/2021/02/24/portland-state-student-entrepreneur-creates-app-to-make-parking-easier/). That experience sparked Raedam.

| Original team | Role |
| --- | --- |
| Omar Waked | Co-founder & CEO |
| Sean Krivonogoff | Co-founder & COO |
| Aaron Price | Electrical Engineer |
| Anthony Bruno | Electrical Engineer |
| Ciera Maiava | Hardware Engineer |
| Dharshanika Selvakumar | Electrical Engineer |
| Miles Breslin | Hardware Engineer |
| Ryan Szto | Mechanical Engineer |
| Austin McKee | Software Engineer |
| Ryan Dean Kirkpatrick | Software Engineer |

[Omar’s account of building Raedam](https://raedam-front-facing-website.web.app/#story) · [Portland Inno and university coverage](https://raedam-front-facing-website.web.app/#press) · [Company history](https://github.com/raedamco/Front-Facing-Website/wiki/Origins)

[Architecture](https://github.com/raedamco/Front-Facing-Website/wiki/Architecture) · [Build and test locally](https://github.com/raedamco/Front-Facing-Website/wiki/Provisioning) · [What’s been verified](https://github.com/raedamco/Front-Facing-Website/wiki/Verification) · [Website source](https://github.com/raedamco/Front-Facing-Website)
