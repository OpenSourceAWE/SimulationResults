# Stability overview, maasvlakte

Worst disk margin per scenario (live controller settings).

| scenario | wind [m/s] | α inner | α guided | verdict | at L [m] | v_a [m/s] | depower | DM guided | τ_kite [s] | bins not rated/total |
|---|---|---|---|---|---|---|---|---|---|---|
| v03.5 | 3.50 | 1.092 | 0.686 | robust | 278 | 12.2 | 0.226 | 0.487 s | 0.413 | 0/19 |
| v04 | 4.00 | 1.114 | 0.695 | robust | 219 | 15.4 | 0.226 | 0.469 s | 0.351 | 0/19 (1 not flown) |
| v05 | 5.00 | 1.206 | 0.703 | robust | 225 | 19.0 | 0.226 | 0.451 s | 0.281 | 0/23 (1 not flown) |
| v06 | 6.00 | 1.298 | 0.701 | robust | 185 | 20.9 | 0.226 | 0.442 s | 0.204 | 0/23 (1 not flown) |
| v07 | 7.00 | 1.327 | 0.727 | robust | 175 | 24.7 | 0.226 | 0.450 s | 0.178 | 1/23 (1 not flown) |
| v08 | 8.00 | 1.329 | 0.743 | robust | 195 | 27.0 | 0.242 | 0.460 s | 0.165 | 1/23 (2 not flown) |
| v08.25 | 8.25 | 1.294 | 0.737 | robust | 195 | 27.0 | 0.251 | 0.458 s | 0.200 | 1/23 (2 not flown) |
| v08.5 | 8.50 | 1.288 | 0.721 | robust | 175 | 27.9 | 0.260 | 0.446 s | 0.204 | 1/23 (2 not flown) |
| v09 | 9.00 | 1.252 | 0.693 | robust | 175 | 29.1 | 0.275 | 0.427 s | 0.187 | 1/23 (2 not flown) |
| v10 | 10.00 | 1.179 | 0.653 | robust | 175 | 31.1 | 0.301 | 0.399 s | 0.184 | 1/23 (2 not flown) |
| v11 | 11.00 | 1.152 | 0.631 | robust | 195 | 31.4 | 0.322 | 0.387 s | 0.194 | 1/23 (2 not flown) **← worst** |

α inner is the disk margin of the course PID closed only around the turn-rate plant (no guidance law); α guided is the disk margin of the actual flown loop, PID → guidance law → kite dynamics with the pattern delay approximation, and is the value that is rated; DM guided is that same guided loop's delay margin, the extra pure delay it could absorb before going unstable. The gravity term of the turn-rate law is c2(u_d)/v_a·sin(ψ)·cos(β), with c1(u_d) and c2(u_d) of the plant identified in the low crosswind pattern (the turn-rate table, data/turn_rate_coeffs.yaml, which the gain schedule uses too); all margins are the worst case over the sign of its pole.
