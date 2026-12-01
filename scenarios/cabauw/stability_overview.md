# Stability overview, cabauw

Worst disk margin per scenario (live controller settings).

| scenario | wind [m/s] | α inner | α guided | verdict | at L [m] | v_a [m/s] | depower | DM guided | τ_kite [s] | bins not rated/total |
|---|---|---|---|---|---|---|---|---|---|---|
| v03 | 3.00 | 1.146 | 0.692 | robust | 356 | 18.7 | 0.226 | 0.445 s | 0.339 | 0/19 |
| v04 | 4.00 | 1.281 | 0.674 | robust | 165 | 20.5 | 0.226 | 0.423 s | 0.210 | 1/23 (1 not flown) |
| v05 | 5.00 | 1.330 | 0.731 | robust | 175 | 25.3 | 0.226 | 0.452 s | 0.150 | 1/23 (2 not flown) |
| v05.5 | 5.50 | 1.296 | 0.731 | robust | 355 | 28.6 | 0.253 | 0.448 s | 0.149 | 1/23 (2 not flown) |
| v05.75 | 5.75 | 1.298 | 0.721 | robust | 325 | 30.2 | 0.263 | 0.441 s | 0.188 | 1/23 (2 not flown) |
| v06 | 6.00 | 1.295 | 0.716 | robust | 175 | 28.7 | 0.261 | 0.440 s | 0.086 | 1/23 (2 not flown) |
| v06.25 | 6.25 | 1.262 | 0.694 | robust | 175 | 29.4 | 0.272 | 0.426 s | 0.088 | 1/23 (2 not flown) |
| v07 | 7.00 | 1.188 | 0.664 | robust | 175 | 30.4 | 0.299 | 0.408 s | 0.107 | 1/23 (2 not flown) |
| v08 | 8.00 | 1.125 | 0.623 | robust | 165 | 32.9 | 0.328 | 0.380 s | 0.161 | 1/23 (1 not flown) |
| v09 | 9.00 | 1.043 | 0.584 | robust | 225 | 35.5 | 0.358 | 0.352 s | 0.195 | 1/20 (1 not flown) |
| v10 | 10.00 | 0.979 | 0.539 | robust | 225 | 37.0 | 0.381 | 0.325 s | 0.234 | 1/20 (1 not flown) **← worst** |

α inner is the disk margin of the course PID closed only around the turn-rate plant (no guidance law); α guided is the disk margin of the actual flown loop, PID → guidance law → kite dynamics with the pattern delay approximation, and is the value that is rated; DM guided is that same guided loop's delay margin, the extra pure delay it could absorb before going unstable. The gravity term of the turn-rate law is c2(u_d)/v_a·sin(ψ)·cos(β), with c1(u_d) and c2(u_d) of the plant identified in the low crosswind pattern (the turn-rate table, data/turn_rate_coeffs.yaml, which the gain schedule uses too); all margins are the worst case over the sign of its pole.
