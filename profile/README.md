# Raedam · Parking, space by space

**A 30-minute search for parking nearly cost Omar Waked his chemistry final.** He arrived late for the exam at Portland State University. He started Raedam to help drivers find an open space close to their destination before leaving home.

[**Explore Raedam**](https://raedam-front-facing-website.web.app/) · [Try enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/) · [Sensor lab](https://raedam-front-facing-website.web.app/lab/) · [Read the wiki](https://github.com/raedamco/Front-Facing-Website/wiki)

[![Finding B12, from the iPhone garage finder to the office dashboards](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch Finding B12](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md) · [Captions](https://raedam-front-facing-website.web.app/media/raedam.srt)

The film imagines how that trip could have gone with Raedam. A student heading to a chemistry final chooses Riverplace Garage for its four-minute walk to campus and 36 open spaces. Follow the student to B12 by the stairs on Level 2, then step into the garage office to see why just four of the 30 occupied spaces need a check.

[Finding B12](https://raedam-front-facing-website.web.app/media/raedam.mp4) combines [licensed footage](https://raedam-front-facing-website.web.app/credits.txt) with an iOS Simulator recording and staff dashboard captures. The demos use independent sample records. At checkout, the driver sees a $1.50 receipt for 45 simulated minutes of parking. No money changes hands.

| | | | |
|:---:|:---:|:---:|:---:|
| [![B12 on an iPhone](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![Occupancy across three floors](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![Sensor demonstration](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) |
| **[Park](https://github.com/raedamco/Apps)** · Find the shortest walk and choose an open space. | **[Manage](https://github.com/raedamco/Admin-Website)** · Find the floor with 19 openings or check a sensor battery. | **[Review](https://github.com/raedamco/Software)** · A space remains occupied after its session ends. | **[Detect](https://github.com/raedamco/Firmware)** · Compare light, echo and paired readings. |

## Would the sensor catch a ten-minute stop?

In the [editable sensor lab](https://raedam-front-facing-website.web.app/lab/), try **Quick stop** with three matching scans. At one-minute intervals, ideal readings confirm occupancy in two to three minutes. At five-minute intervals, the third reading usually comes after the driver has left. Adjust the hourly rate and unpaid share to see how much of that delay could affect receipts.

[Compare five sensor setups](https://raedam-front-facing-website.web.app/lab/#technical) or [work through the detection math](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md). The portable library includes seven sketches [compiled across 20 Arduino targets](https://github.com/raedamco/Firmware/blob/master/docs/boards.md).

## One minute on level two

Open [B12](https://theory-parking.web.app/?space=B12) and compare its paid session with [B14](https://theory-parking.web.app/?space=B14). Mark B14 reviewed. The queue falls from four to three. All 30 spaces remain occupied because reviewing a record leaves the sensor reading unchanged.

## The original team

Portland State covered [the search for parking that started Raedam](https://www.pdx.edu/news/cube-program-provides-launchpad-student-entrepreneurs) and [how Omar turned his experience into a student venture](https://insideportlandstate.pdx.edu/2021/02/24/portland-state-student-entrepreneur-creates-app-to-make-parking-easier/).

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
