# Hash timing experiment

How much does the size of a timing batch affect the measured cost of one hash? This coursework experiment keeps the input fixed and varies the number of calls between timer readings.

[Download the 48 timing measurements as CSV](measurements.csv)

## Mean time per call in milliseconds

| Lab implementation | 1 call | 10 calls | 100 calls | 1,000 calls |
| --- | ---: | ---: | ---: | ---: |
| BLAKE-256 | 0.273453 | 0.064944 | 0.029295 | 0.008977 |
| Skein-256 | 0.226335 | 0.020889 | 0.013589 | 0.009539 |
| SHA-256 | 0.248158 | 0.040941 | 0.019611 | 0.015967 |
| Keccak-256 | 0.466591 | 0.179368 | 0.314061 | 0.075719 |

For SHA-256 the average fell from about 248 microseconds for a single call to 16 microseconds per call in batches of 1,000. The trend was uneven for Keccak-256, where the 100-call batch took longer per call than the 10-call batch.

## How the data was collected

This is a fresh run of the JavaScript functions from a university lab using Node.js 24.24.0. The functions were supplied with the lab. The [SHA3-JS project](https://github.com/drostie/sha3-js) is credited in the lab source. The names above follow the lab labels. This repository contains the measurements and analysis only.

- Input for every call was the UTF-8 string `Cryptographic hash functions laboratory work 4` without a trailing newline.
- Each batch was timed three times with `performance.now()`. Timings include input conversion. Each call processed the original message.
- To check the last timing column in the [CSV](measurements.csv), add the three batch totals and divide by three times the iteration count. In a spreadsheet use `=AVERAGE(C2:E2)/B2`.
- The digest stayed constant across batch sizes for each function. The SHA-256 output also matched Python's hashlib for this input.

## Limits

Batch sizes ran in ascending order without a separate warm-up. Timer overhead, runtime optimization and scheduling may all affect the results. The data cannot isolate those effects or establish a general speed ranking. A follow-up experiment could randomize batch order, warm up each implementation and record more trials.
