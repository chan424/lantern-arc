# Lantern Arc

Interactive projectile motion laboratory for the classroom.

Set the launch angle and speed, change gravity, and watch the ball fly. The bench shows the path, measures the range and the highest point, and compares the flight with the theoretical values from the equations of motion. Everything stays in the browser. No account and no network.

## Use

Open `index.html` in any modern browser. The page works offline after the first load.

## Controls

- Angle: launch direction from the horizontal, 0° to 90°.
- Speed: initial speed in metres per second.
- Gravity: gravitational acceleration (default 9.81 m/s²).
- Launch: fire the ball and draw the arc.
- Reset: clear the canvas and return the ball to the launcher.

Measured values and the theoretical range, height, and time of flight appear beside the canvas. Previous settings are kept in localStorage.

## Classroom notes

Useful for introducing projectile motion, the independence of horizontal and vertical motion, and the effect of gravity and launch angle on range. The theoretical formulas assume no air resistance.

## Files

- `index.html` — the complete application
- `style.css` — layout and colours
- `README.md` — this file

Local only. No external services.