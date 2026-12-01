# Servo compensation (opt-in)

An addition of this fork, for the SO-100 / SO-101 (`SO100Hardware`). It is off unless
a request asks for it: without the query parameter `compensate`, `POST /joints/write`
writes and answers exactly what it did before (tests pin the motor units and the
response bytes of the base commit).

## What it does

A measured model of the servos predicts, per arm joint, where a servo ends relative to
its command: a constant, the sag under gravity, a lag times the commanded speed, and a
friction band on the side the joint comes from. A compensated write sends the request
minus that predicted error, so that the servo ends on the request. It is feed-forward:
it reads the requests only, never the arm. The gripper is not modelled and is written
as requested. Each joint's correction is bounded to 60 ticks: the runtime clips it, a
config file may tighten the bound (`max_ticks`) and never widen it, and the server itself
compares every command with its request in motor units before it writes (below).

The model's equation and the stream logic are `phosphobot/hardware/servo_compensation.py`,
a verbatim copy of a file of another repository (source, commit and sha256 in its header;
a test pins the sha256 of the copy). The server's part is `phosphobot/compensated_write.py`.

## Enabling it

Start the server with the environment variable `PHOSPHOBOT_SERVO_COMPENSATION` set to
the path of the config file (schema 1: per arm serial the parameters, signs and offsets,
the gravity chain, `max_ticks`).

- The file is read once, at the first request that asks for compensation, and a log line
  says what was loaded (`Servo compensation config loaded from ...`).
- Variable unset: requests that ask for compensation are refused with 409
  (`servo compensation is not configured on this server (PHOSPHOBOT_SERVO_COMPENSATION is unset)`).
- File unreadable, not JSON, of another schema, with a `max_ticks` that is not a number
  in (0, 60], or with an arm whose `validation_passed` is not true: they are refused
  with 500, and an error is logged. The file is not read again: correct it and restart
  the server.
- In both cases the server runs as usual and every other request is unchanged.

### The operator's STOP: `PHOSPHOBOT_STOP_FILES`

On this rig STOP is a file on the clients' side: while it exists, nothing may move, and
clients check it before every write. The server's rest timer (below) is the one writer
they cannot hold back, so the server is told the same files:
`PHOSPHOBOT_STOP_FILES` = their paths, separated by `os.pathsep` (`:` on Linux). It is
read once, together with the config file, and logged (`STOP files watched: [...]`, or the
warning `no STOP file is configured: the rest timer cannot honour a STOP`).

While any of those paths exists:

- the rest timer writes nothing, logs `STOP file <path> present: the rest command of arm
  <serial> was not written`, and voids the arm's streams. It checks immediately before
  its write, after its reads of the bus;
- a compensated `/joints/write` is refused with 423
  (`STOP file <path> is present: nothing was written`), and nothing changes (see
  Refusals);
- uncompensated writes and every other endpoint are untouched: holding those back is the
  clients' part, as before.

A path that cannot be checked for another reason than that it does not exist (no
permission on a directory, an I/O error) counts as present, and that is logged. The
directory entry is what counts: a link that leads nowhere is a STOP file.

**With no STOP file configured, a caller must name its last request (`final=true`), so
that the timer never starts.** The response says how many are watched (`stop_files`,
below): a client can refuse to rely on the timer when it is 0.

## The request

`POST /joints/write?compensate=full|static[&final=true]` (with `robot_id` and/or
`serial` as usual), body `{"angles": [six angles], "unit": "rad"}`.

- `static`: the constant and the sag. No speed is used.
- `full`: also the lag and the friction. Speed and direction come from the successive
  requests of the arm's stream, stamped with the server's `time.monotonic()` when each
  request is handled.

The server keeps one stream per arm and per value of `compensate`. A request with the
other value starts that stream anew.

`final` (default `false`) says that this request is the last one of its move. Its
command carries no speed term: the constant, the sag and the friction on the side the
joint arrives from (but see version 5 below for a joint that was commanded past this
request). No rest command follows, and the timer of the request before is
cancelled. With `static` it is accepted and changes nothing in the command.

### Runtime version 5 (2026-11-25): the lead is rate-limited

The lead of a command is its lag x speed part. Two things changed in the runtime, both
after measurements on the arm, and neither changes the request or the config format:

- **The lead moves by at most 4 ticks a request** (`LEAD_SLEW_TICKS`), up when a move
  starts or speeds up and down when it slows or the request is held. A jump of the
  commanded speed used to become a jump of the command, up to the whole bound of 60
  ticks in one request; on 2026-11-25 an elbow rang for two seconds after one. A line at
  0.3 rad/s and 15 Hz now has its full lead after 3 requests on the shoulder lift (12
  ticks) and after 8 on the base (32 ticks). A stream that holds its last request lets
  the lead go out over as many requests; while some is left the stream still counts as
  moving, and if the requests stop then, the rest timer takes the remainder back.
- **On a `final` request, a joint whose previous command already lay past that request
  gets no friction side** (its lead was larger than the last step, which on a steady
  line means a lag longer than the interval between requests: at 15 Hz the base and the
  wrist joints of both arms and, barely, the right elbow; not the shoulder lifts). Such a joint runs on and
  was seen to come to rest on either side of the request, so a friction correction for
  the side it moved on was wrong half of the time. It keeps no side until it moves again.
  A joint that arrives from the side it moved on keeps that side, as before.

### Runtime version 7 (2026-11-30): the request rate no longer changes it

The callers of the SO-101 tools now stream 40 requests a second: at 11-15 the arm shook at
the write rate on every move (each request is a step of the target, and the servos at P 48
snap to it). Version 5 took a joint's speed from one step and let the lead move 4 ticks a
request. At 40 Hz a step is a third as large, so its unevenness (the bends of a joint path,
rounding) weighs three times as much, and 4 ticks a request is 160 ticks a second: on the
right arm the commands then jolted 2 to 5 times as much as the requests underneath. Now:

- **The speed is the step over about 1/15 s of requests** (`SPEED_WINDOW_S`): one step at
  15 Hz, three at 40 Hz; still over the usual interval, so the send times' jitter does not
  enter, and over the last step alone after a break.
- **The lead's step scales with the interval**: at most `LEAD_SLEW_TICKS` x (usual
  interval x 15), never more than `LEAD_SLEW_TICKS`: 60 ticks a second at any rate.

At 15 requests a second and slower both are version 5's, request by request. Offline, on
the 40 Hz requests recorded on the arm, the jolt the compensation adds to the commands
halves. The stream keeps its last requests (`_hist`), which the server saves and restores
with the rest of its state around a refused request.

### Runtime version 8 (2026-11-30): a joint that reverses is not kicked

At a turn of the requested path a joint reverses: its lead changes sign and its friction
side flips. In version 7 that moved the command of the right elbow and wrist flex by 12-13
ticks within 0.1 s at every corner of a W drawn in the air, and the pen's height dipped
about 2 mm after each. The config file may now carry a `slew` block:

```json
"slew": {"lead_ticks_s": 20.0, "friction_flip_s": 0.4}
```

- `lead_ticks_s`: the lead's fastest change, more than 0 and at most 60 (the default).
- `friction_flip_s`: the time the friction side takes for a whole flip, 0 (the default: at
  once) to 2 seconds.

A config can slow these corrections and cannot speed them; anything else in `slew` is
refused when the file is loaded. Without the block this is version 7. The stream keeps
the side it is moving to (`_dir_want`), saved and restored with the rest of its state.

A caller that knows the last point of its move should name it. The rest timer (below)
is the fallback for a stream that just stops, and it leaves a short overshoot: until it
fires, the servo follows a command that leads past the request (measured 2026-11-24 on
the right arm: 15 to 31 ticks for about 0.15 s when a 0.3 rad/s line stops dead).

The response has one more field, only on compensated writes:

```json
{"status": "ok", "robot_id": 1, "serial": "5A68009540", "bus_write": true,
 "compensation": {"terms": "full", "correction_ticks": [0, 1, -7, -3, 1], "final": false,
                  "stop_files": 1}}
```

`correction_ticks`: motor units of the command minus motor units of the request, for the
five arm joints, as written. `final`: as requested. `stop_files`: the number of STOP
files this server watches (0 when `PHOSPHOBOT_STOP_FILES` is unset: the rest timer
cannot honour a STOP).

**A client must check that the response has the `compensation` object.** The server
refuses `compensate` or `final` sent in the JSON body, but it cannot catch a misspelt
query key (`?Compensate=full`, `?compensated=full`): FastAPI ignores unknown query
keys, and such a request is an ordinary uncompensated write answered 200 without
`compensation`.

### Runtime version 9 (2026-12-01): the friction side at drawing speed

The friction side was `tanh(v / 20 ticks/s)`, the speed scale of the bench fit (paths at
about 200 ticks/s). While a picture is drawn the joints move at 7 to 45 ticks/s, where that
gives a third to nine tenths of the friction term, although a servo's dead band is as wide
at 7 ticks/s as at 70. Measured in the air on the right arm, the base and the shoulder lift
were corrected by half and the pen's height changed 3 mm at every turn of the path, with
the compensation as without. An arm of the config file may now carry:

```json
"friction_v0_ticks_s": 3.0
```

- 1 to 20 ticks/s; the default, 20, is version 8 exactly. A config can sharpen the friction
  side and cannot soften it; anything outside the range is refused when the file is loaded.
- It belongs with lag and friction values fitted at that speed. Config version 4 carries
  them for the right arm (per joint a dead band of 3.5 to 5.75 ticks and 20 to 45 ms of
  lag, from in-air runs at 40 requests a second); the left arm is version 2's.
- The stream's state is unchanged (nothing new to save and restore).

## Refusals

A request that asks for compensation and cannot have it is refused and nothing is
written. There is no fallback to an uncompensated write.

| Status | Reason |
|--------|--------|
| 400 | the body has a key `compensate` or `final` (they are query parameters; whether or not the query has them). `unit` is not `rad`, `joints_ids` is given, not six angles, an angle (or its command) outside -pi..pi, or the robot is not an SO-100/SO-101. Also `final=true` without `compensate`: a caller that believes it is compensated is not served an uncompensated write |
| 409 | `PHOSPHOBOT_SERVO_COMPENSATION` is unset; or the arm's serial is not in the config; or the arm's loaded calibration (the six `servos_offsets_signs` and `servos_offsets`) is not the one in the config for that serial; or this server changed the servo gains since it last wrote the calibration's (below); the detail says which |
| 423 | a STOP file is present (or cannot be checked); the detail names it |
| 422 | `compensate` is neither `full` nor `static`, or `final` is not a boolean |
| 500 | the config file cannot be used; or the command computed for this request is more than 60 (+1 for the truncation) motor units from the request on an arm joint, or changes the gripper at all (a fault on the server's side; the detail names the joint and the units) |
| 503 | the arm is off the bus (also with `--only-simulation`: the simulation is never compensated) |
| 502 | the bus write failed; the arm's streams are void |

A request that is refused before the bus was touched (every row but the last) changes
nothing: the arm's stream is as after the last accepted request, the rest command of
that request still comes, and the raw read still reports that request.

## The rest command

The last command of a moving `full` stream carries a lead (lag x speed, see version 5
above). A servo left with it
rests past the request (up to 27 ticks were measured). So after a `full` write whose
command carries a lead (not a `final` one; also a held request whose lead has not gone
out yet), the server starts a one-shot timer for
that arm on its event loop. If no further compensated request for the arm arrives within

    REST_DELAY_S = 1.5 x the stream's usual interval between requests, within 0.08 .. 0.30 s

it writes the stream's rest command once (the last request with the constant and the sag
only: no speed, and no friction side, because the joint ran on while the stop went
unnoticed and comes back), through the same write path. A further compensated request cancels the timer.

The timer writes nothing while a STOP file is present (see `PHOSPHOBOT_STOP_FILES`
above; with none configured it cannot know of a STOP).

Before it writes, the timer reads the bus: `Torque_Enable`, then the six `Goal_Position`
registers (each read tried twice). The rest command is not written when the arm is off
the bus, when torque is not on for all six servos, or when the goal registers are not
the motor units of the stream's last command: then somebody else wrote this arm (a mover
of the server in a thread of its own that slipped between, or another process on the
bus), and its goal is left alone. A rest command that was not written is logged
(`the rest command of arm ... was not written: ...`) and voids the arm's streams.

A client that needs the arm at rest on its request and did not send `final` waits at
least `REST_DELAY_S` after its last request. The timer runs on the server's event loop, which also executes the
requests and their bus I/O one at a time: under load the rest command comes later, not
earlier.

## Anything else that writes the arm's goal

voids the arm's streams and cancels its rest timer: an uncompensated `/joints/write`,
`/torque/toggle` (either way), the move endpoints (`/move/init`, `/move/absolute`,
`/move/relative`, `/move/sleep`, `/move/hello`, `/move/teleop` and the teleoperation
sockets), `/calibrate`, `/robot/disconnect`, a USB drop, and the loops that run inside
the server (leader-follower, gravity compensation, playback, AI control). All of them end
in six methods of `SO100Hardware` (`write_motor_position`, `write_group_motor_position`,
`enable_torque`, `disable_torque`, `calibrate_motors`, `disconnect`), and these call
`SO100Hardware._goal_written`. The next compensated request starts a stream: no speed,
no direction.

## The raw read

`POST /joints/read/raw` has two more fields:

- `requested_position`: the last compensated request, six motor units, converted as an
  uncompensated write converts radians. `goal_position` stays what the register holds:
  the compensated command.
- `compensation`: `"full"` or `"static"`.

Both are `null` when the arm's last goal write was not a compensated one (including
after a compensated write or a rest command that failed).

## Notes for callers

- Do not mix compensated writes with another mover of the same arm.
- Gains. The model assumes the PID gains of the arm's calibration, which the server
  writes at every torque on. The gravity loop and the leader-follower loop write other
  gains and put back gains of their own choosing. From any such write until the next
  torque on that writes all six servos, compensated requests are refused 409
  (`the servo gains were changed by this server (gravity or leader-follower loop);
  switch torque on again to write the calibration's gains`). Limit: a server that has
  written no gains yet does not refuse, and the servos then hold whatever the last
  session or their EEPROM left. After a server that was stopped during one of those
  loops, switch torque on once before the first compensated request.
- The fork converts radians to motor units with `int()`: request and command are each
  truncated, so the correction as written is within one unit of the model's.
- The simulation mirror of the arm is set to the command, not to the request.

## Tests

```bash
cd phosphobot
uv run pytest tests/phosphobot/servo_compensation -p no:xdist
```

They use the S1a harness (real `SO100Hardware` objects on a fake bus) and its guard: no
test can open a serial port or connect to the rig's services.

To update the runtime: replace everything below the header of
`phosphobot/hardware/servo_compensation.py` with the new source file, and change the
commit and sha256 in the header and in `tests/phosphobot/servo_compensation/test_runtime_copy.py`.
