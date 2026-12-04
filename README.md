# Functional Analog Clock (Python Turtle)

A simple analog clock built with Python's `turtle` library. It shows the
current local time with hour, minute, and second hands that update automatically.

## Requirements
- Python 3
- turtle support (it comes with Python; it needs Tkinter, which is included in
  most standard Python installs)
- No external libraries are used. Only `math`, `turtle`, and `datetime`.

## How to run
1. Save `analog_clock.py` in a folder.
2. Open a terminal in that folder.
3. Run:

       python analog_clock.py

   (On some systems use `python3 analog_clock.py`.)
4. A window opens showing the clock. It keeps running until you close the window.

## Design summary

**Structure** - The code is split into three functions:
- `draw_face()` draws the circular dial and the numbers 1-12. It runs once.
- `draw_hand(length, clock_angle, width)` draws one hand from the center.
- `update_clock()` reads the time, redraws the three hands, and schedules
  itself to run again.

**Clean rendering** - Two separate turtles are used. The `face` turtle draws
the static dial once and never redraws it. The `hands` turtle is cleared and
redrawn on every update, so old hands never pile up. `screen.tracer(0)` turns
off automatic animation and `screen.update()` shows each finished frame at
once, which prevents flickering.

**Real-time updates** - `update_clock()` ends with
`screen.ontimer(update_clock, 200)`, so it refreshes every 200 ms (5 times a
second). This is faster than once per second, so the second hand never skips.
No `while` loop or `sleep` is used, so the window stays responsive.

**Time and angles** - The current time comes from `datetime.now()`.
Angles are measured clockwise from 12 o'clock:
- Second hand: `second * 6` degrees (360 / 60)
- Minute hand: `(minute + second / 60) * 6` degrees, so it moves smoothly
- Hour hand: `(hour % 12 + minute / 60) * 30` degrees (360 / 12), so it
  moves gradually during the hour instead of jumping

**Angle conversion** - Turtle measures angles counter-clockwise from east,
while a clock measures clockwise from 12. The conversion is
`turtle_heading = 90 - clock_angle`.

**Number placement** - Each number `n` is placed at angle `n * 30` degrees on a
circle of radius 170, using `x = 170 * sin(angle)` and `y = 170 * cos(angle)`.
Using sine for x and cosine for y puts 12 at the top and moves clockwise.

## Hand lengths
| Hand   | Length | Thickness |
|--------|--------|-----------|
| Hour   | 100    | 6         |
| Minute | 150    | 4         |
| Second | 170    | 2         |

## Files
- `analog_clock.py` - the program
- `README.md` - this file
-  Screenshot of the clock while running.

 NAME: AARON GIRMACHEW KEFYALEW
 ID: UGR/3761/17
 Section: 1
 
