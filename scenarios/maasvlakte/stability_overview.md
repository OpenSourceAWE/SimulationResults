# Stability overview, maasvlakte

Worst disk margin per scenario (live controller settings).

| scenario | wind [m/s] | α inner | α guided | verdict | at L [m] | v_a [m/s] | depower | DM guided | τ_kite [s] | bins not rated/total |
|---|---|---|---|---|---|---|---|---|---|---|
| v03.5 | 3.50 | 1.097 | 0.691 | robust | 278 | 12.2 | 0.226 | 0.490 s | 0.412 | 0/19 |
| v04 | 4.00 | 1.113 | 0.695 | robust | 219 | 15.4 | 0.226 | 0.469 s | 0.351 | 0/19 (1 not flown) |
| v05 | 5.00 | 1.206 | 0.702 | robust | 275 | 19.2 | 0.226 | 0.450 s | 0.282 | 0/23 (1 not flown) |
| v06 | 6.00 | 1.295 | 0.670 | robust | 235 | 22.6 | 0.226 | 0.412 s | 0.206 | 0/23 (1 not flown) |
| v07 | 7.00 | 1.325 | 0.675 | robust | 175 | 24.9 | 0.226 | 0.408 s | 0.176 | 1/23 (1 not flown) |
| v08 | 8.00 | 1.333 | 0.691 | robust | 205 | 27.6 | 0.242 | 0.416 s | 0.168 | 1/23 (2 not flown) |
| v08.25 | 8.25 | 1.293 | 0.688 | robust | 175 | 26.9 | 0.251 | 0.419 s | 0.172 | 1/23 (2 not flown) |
| v08.5 | 8.50 | 1.292 | 0.670 | robust | 195 | 29.2 | 0.260 | 0.402 s | 0.194 | 1/23 (2 not flown) |
| v09 | 9.00 | 1.251 | 0.639 | robust | 175 | 29.0 | 0.275 | 0.385 s | 0.185 | 1/23 (2 not flown) |
| v10 | 10.00 | 1.179 | 0.596 | robust | 175 | 31.0 | 0.301 | 0.356 s | 0.186 | 1/23 (2 not flown) |
| v11 | 11.00 | 1.149 | 0.574 | robust | 175 | 32.7 | 0.322 | 0.342 s | 0.193 | 1/23 (2 not flown) **← worst** |

α inner is the disk margin of the course PID closed only around the turn-rate plant (no guidance law); α guided is the disk margin of the actual flown loop, PID → guidance law → kite dynamics with the pattern delay approximation, and is the value that is rated; DM guided is that same guided loop's delay margin, the extra pure delay it could absorb before going unstable. The gravity term of the turn-rate law is c2(u_d)/v_a·sin(ψ)·cos(β), with c1(u_d) and c2(u_d) of the plant identified in the low crosswind pattern (the turn-rate table, data/turn_rate_coeffs.yaml, which the gain schedule uses too); all margins are the worst case over the sign of its pole.
