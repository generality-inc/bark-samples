# qwen3-235b-a22b Results

```
============================================================
TEST RESULTS SUMMARY
============================================================

Tasks analyzed: 46
  Passed tasks: 0
  Failed tasks: 46
  Task pass rate: 0.0%

Individual tests:
  Total:  523
  Passed: 276
  Failed: 247
  Pass rate: 52.8%

------------------------------------------------------------
BREAKDOWN BY CATEGORY:
------------------------------------------------------------
  tool_call:
    Total: 231, Passed: 189, Failed: 42, Rate: 81.8%
  read_document:
    Total: 98, Passed: 1, Failed: 97, Rate: 1.0%
  tool_order:
    Total: 82, Passed: 0, Failed: 82, Rate: 0.0%
  db_diff:
    Total: 112, Passed: 86, Failed: 26, Rate: 76.8%

------------------------------------------------------------
FAILED TASKS:
------------------------------------------------------------
  runs/qwen3-235b-a22b/fail/0001_20251204_012826/tests.log: 7/11 passed, 4 failed
  runs/qwen3-235b-a22b/fail/0003_20251204_012828/tests.log: 5/8 passed, 3 failed
  runs/qwen3-235b-a22b/fail/0004_20251204_182702/tests.log: 6/11 passed, 5 failed
  runs/qwen3-235b-a22b/fail/0006_20251204_012826/tests.log: 8/13 passed, 5 failed
  runs/qwen3-235b-a22b/fail/0007_20251204_012826/tests.log: 9/13 passed, 4 failed
  runs/qwen3-235b-a22b/fail/0008_20251204_012828/tests.log: 6/8 passed, 2 failed
  runs/qwen3-235b-a22b/fail/00090_20251204_012827/tests.log: 9/15 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00091_20251204_012826/tests.log: 5/14 passed, 9 failed
  runs/qwen3-235b-a22b/fail/00092_20251204_012831/tests.log: 6/12 passed, 6 failed
  runs/qwen3-235b-a22b/fail/0010_20251204_012826/tests.log: 5/8 passed, 3 failed
  runs/qwen3-235b-a22b/fail/00110_20251204_012832/tests.log: 4/8 passed, 4 failed
  runs/qwen3-235b-a22b/fail/00120_20251204_013032/tests.log: 6/12 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00121_20251204_013037/tests.log: 8/12 passed, 4 failed
  runs/qwen3-235b-a22b/fail/00122_20251204_182702/tests.log: 6/12 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00130_20251204_013056/tests.log: 5/13 passed, 8 failed
  runs/qwen3-235b-a22b/fail/00140_20251204_013103/tests.log: 7/14 passed, 7 failed
  runs/qwen3-235b-a22b/fail/00141_20251204_013128/tests.log: 7/14 passed, 7 failed
  runs/qwen3-235b-a22b/fail/00142_20251204_013133/tests.log: 7/14 passed, 7 failed
  runs/qwen3-235b-a22b/fail/00150_20251204_013246/tests.log: 7/13 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00151_20251204_013301/tests.log: 6/13 passed, 7 failed
  runs/qwen3-235b-a22b/fail/00152_20251204_013307/tests.log: 6/13 passed, 7 failed
  runs/qwen3-235b-a22b/fail/00160_20251204_013308/tests.log: 8/14 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00170_20251204_013321/tests.log: 9/15 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00171_20251204_013334/tests.log: 6/15 passed, 9 failed
  runs/qwen3-235b-a22b/fail/00172_20251204_013358/tests.log: 6/15 passed, 9 failed
  runs/qwen3-235b-a22b/fail/00220_20251204_013406/tests.log: 4/6 passed, 2 failed
  runs/qwen3-235b-a22b/fail/00320_20251204_182702/tests.log: 4/7 passed, 3 failed
  runs/qwen3-235b-a22b/fail/00330_20251204_013410/tests.log: 7/12 passed, 5 failed
  runs/qwen3-235b-a22b/fail/00350_20251204_013417/tests.log: 5/9 passed, 4 failed
  runs/qwen3-235b-a22b/fail/00361_20251204_013553/tests.log: 6/14 passed, 8 failed
  runs/qwen3-235b-a22b/fail/00362_20251204_013558/tests.log: 6/15 passed, 9 failed
  runs/qwen3-235b-a22b/fail/00370_20251204_182702/tests.log: 4/9 passed, 5 failed
  runs/qwen3-235b-a22b/fail/00371_20251204_013608/tests.log: 5/9 passed, 4 failed
  runs/qwen3-235b-a22b/fail/00380_20251204_013619/tests.log: 5/9 passed, 4 failed
  runs/qwen3-235b-a22b/fail/00391_20251204_013635/tests.log: 9/14 passed, 5 failed
  runs/qwen3-235b-a22b/fail/00392_20251204_182702/tests.log: 9/15 passed, 6 failed
  runs/qwen3-235b-a22b/fail/00410_20251204_013646/tests.log: 4/9 passed, 5 failed
  runs/qwen3-235b-a22b/fail/00420_20251204_013653/tests.log: 4/9 passed, 5 failed
  runs/qwen3-235b-a22b/fail/0043_20251204_013658/tests.log: 1/8 passed, 7 failed
  runs/qwen3-235b-a22b/fail/0044_20251204_182702/tests.log: 1/8 passed, 7 failed
  runs/qwen3-235b-a22b/fail/0045_20251204_013703/tests.log: 7/11 passed, 4 failed
  runs/qwen3-235b-a22b/fail/0046_20251204_013756/tests.log: 7/11 passed, 4 failed
  runs/qwen3-235b-a22b/fail/0047_20251204_013820/tests.log: 7/11 passed, 4 failed
  runs/qwen3-235b-a22b/fail/0058_20251204_013826/tests.log: 5/8 passed, 3 failed
  runs/qwen3-235b-a22b/fail/0059_20251204_013825/tests.log: 7/11 passed, 4 failed
  runs/qwen3-235b-a22b/fail/0060_20251204_013839/tests.log: 5/8 passed, 3 failed
============================================================
```
