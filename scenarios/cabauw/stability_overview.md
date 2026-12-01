# Stability overview, cabauw

Worst disk margin per scenario (live controller settings).

| scenario | wind [m/s] | α inner | α guided | verdict | at L [m] | v_a [m/s] | depower | DM guided | τ_kite [s] | bins not rated/total |
|---|---|---|---|---|---|---|---|---|---|---|
| v03 | 3.00 | 1.154 | 0.697 | robust | 356 | 18.7 | 0.226 | 0.448 s | 0.338 | 0/19 |
| v04 | 4.00 | 1.280 | 0.658 | robust | 275 | 23.2 | 0.226 | 0.401 s | 0.212 | 1/23 (1 not flown) |
| v05 | 5.00 | 1.332 | 0.679 | robust | 175 | 25.3 | 0.226 | 0.410 s | 0.152 | 1/23 (2 not flown) |
| v05.5 | 5.50 | 1.335 | 0.679 | robust | 225 | 27.5 | 0.244 | 0.407 s | 0.166 | 1/23 (2 not flown) |
| v05.75 | 5.75 | 1.296 | 0.663 | robust | 285 | 29.5 | 0.261 | 0.396 s | 0.168 | 1/23 (2 not flown) |
| v06 | 6.00 | 1.262 | 0.659 | robust | 325 | 29.7 | 0.273 | 0.398 s | 0.172 | 1/23 (2 not flown) |
| v06.25 | 6.25 | 1.259 | 0.639 | robust | 175 | 29.4 | 0.272 | 0.383 s | 0.092 | 1/23 (2 not flown) |
| v07 | 7.00 | 1.187 | 0.606 | robust | 175 | 30.4 | 0.299 | 0.364 s | 0.111 | 1/23 (2 not flown) |
| v08 | 8.00 | 1.138 | 0.564 | robust | 195 | 33.0 | 0.329 | 0.335 s | 0.145 | 1/23 (2 not flown) |
| v09 | 9.00 | 1.038 | 0.517 | robust | 225 | 35.2 | 0.359 | 0.304 s | 0.193 | 1/20 (1 not flown) |
| v10 | 10.00 | 0.970 | 0.453 | marginal | 235 | 36.0 | 0.382 | 0.266 s | 0.186 | 1/20 (2 not flown) **← worst** |

α inner is the disk margin of the course PID closed only around the turn-rate plant (no guidance law); α guided is the disk margin of the actual flown loop, PID → guidance law → kite dynamics with the pattern delay approximation, and is the value that is rated; DM guided is that same guided loop's delay margin, the extra pure delay it could absorb before going unstable. The gravity term of the turn-rate law is c2(u_d)/v_a·sin(ψ)·cos(β), with c1(u_d) and c2(u_d) of the plant identified in the low crosswind pattern (the turn-rate table, data/turn_rate_coeffs.yaml, which the gain schedule uses too); all margins are the worst case over the sign of its pole.
