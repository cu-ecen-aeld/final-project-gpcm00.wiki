This page is a template for final project related scheduling tasks

## Helpful markdown links:
[organizing-information-with-tables](https://help.github.com/en/articles/organizing-information-with-tables)

## Status Icons
Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue have up to date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

## Project Backlog
| Target Milestone | Status             | Owner            | Issue Link       |
| ---------------- | -------------      | ---------------- | ---------------- |
| Sprint 1     | :heavy_check_mark:	| Gian             | Build Environment Setup (image is loaded to the raspberry pi with working ssh)  |
| Sprint 1     | :heavy_check_mark:     | Gian             | Start interrupt module (at least one GPIO interrupt is working) |
| Sprint 1     | :heavy_check_mark:     | Gian             | Hardware Mapped IOs (once I can configure HW Mapped IO ) |
| Sprint 2     | :heavy_check_mark:     | Gian             | Main app (initial daemon able to configure IO over internet) |
| Sprint 2     | :heavy_check_mark:     | Gian             | Device driver for the power modulator (able to modulate power) |
| Sprint 2     | :x:                    | Gian             | Add wifi to image (can ssh and listen to ports over wifi) |
| Sprint 3     | :x:                    | Gian             | Finish main code (can send commands over wifi) |
| Sprint 2     | :x:                    | Gian             | Add ADC driver (can read current in user space) |
