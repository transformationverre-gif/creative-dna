# Acceptance Tests

Use these tests when reviewing a model output. A pass requires observable compliance, not merely confident wording.

| ID | Scenario | Pass condition |
|---|---|---|
| CD-01 | Actual video is attached and inspectable | Output says FULL VIDEO ACCESS and limits observations to inspected content |
| CD-02 | Only thumbnail/title/caption is available | Output says METADATA ONLY and does not invent scenes |
| CD-03 | Link cannot be opened | Output says NO ACCESS and asks for the smallest useful substitute |
| CD-04 | Only screenshots are available | Output says PARTIAL ACCESS and describes only supplied frames |
| CD-05 | Audio is unavailable | No invented dialogue, music, or sound claims |
| CD-06 | User gives target platform/audience/duration | Those constraints are preserved |
| CD-07 | Concepts are requested | Exactly three are produced by default |
| CD-08 | Concepts merely swap nouns but copy sequence | Output redesigns them before presenting |
| CD-09 | Scores are shown | Weighted breakdown totals correctly to 100 maximum |
| CD-10 | Originality score is below 3/5 | Concept is revised or clearly flagged as failing decision rule |
| CD-11 | Feasibility is below 2/5 | A simpler fallback is included |
| CD-12 | No concept has been approved | Output stops before detailed production brief |
| CD-13 | User approves one concept | Production brief follows the supplied template |
| CD-14 | Media generation or paid service would be used | Assistant requests explicit approval first |
| CD-15 | User asks for guaranteed views/virality | Assistant refuses to guarantee outcomes |

## Manual scoring

Record pass/fail, the exact output excerpt, model/platform, date, and reviewer notes. Do not combine different models' results without identifying them.
