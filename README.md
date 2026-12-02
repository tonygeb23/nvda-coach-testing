# NVDA Coach Testing

Test builds of [NVDA Coach](https://github.com/tonygeb23/nvdaCoach-), the free
add-on that teaches NVDA from inside NVDA. Try what is coming before it is
released, tell us what goes wrong, and suggest what to test next.

**Latest test build:** typing prototype 2, 2 December 2026. It adds typing
lessons.

## Get it

1. [Download the latest test build](https://github.com/tonygeb23/nvda-coach-testing/releases/latest).
   The `.nvda-addon` file is under Assets.
2. Open the file. NVDA asks you to confirm the install, then asks to restart.
3. Press NVDA+Shift+C.

The test build replaces the NVDA Coach you have now. Your lesson progress
stays. To go back, [download NVDA Coach 1.7.2](https://github.com/tonygeb23/nvdaCoach-/releases/download/v1.7.2/nvdaCoach-1.7.2.nvda-addon)
and open it. If NVDA's Add-on Store offers NVDA Coach 1.7.2 as an update,
installing it does the same: it replaces the test build.

Test builds are unfinished, so expect rough edges.

## What's in this build

NVDA+Shift+C now opens a menu with three choices: Screen reader training,
Typing and Quit. Screen reader training is NVDA Coach 1.7.1, unchanged.

Typing is new:

- **Touch-typing lessons** for the home, top and bottom rows. There are 35,
  the first 35 lessons of Word Champion's typing course. Each exercise is
  spoken and you type it key by key. If you press a wrong key, you hear which
  key to press.
- **Keyboard explorer.** Press any key to hear its name, where it is and which
  finger presses it.
- **One-minute speed test.**

Typing is in English only for now, for US and UK keyboards.

**Coming next:** the speed test changes to free typing. You type anything you
like for one minute, and it scores your speed, spelling, punctuation and
capital letters.

## What to test

[TESTING.md](TESTING.md) lists what to try in this build and what should
happen.

## Tell us what you find

You need a free GitHub account to post.

- [Report a problem](https://github.com/tonygeb23/nvda-coach-testing/issues/new?template=problem.yml)
- [Give feedback or suggest a change](https://github.com/tonygeb23/nvda-coach-testing/issues/new?template=feedback.yml)
- [Suggest something to test](https://github.com/tonygeb23/nvda-coach-testing/issues/new?template=testing-idea.yml)
- [Comments and questions](https://github.com/tonygeb23/nvda-coach-testing/discussions)

Before you report a problem, check the
[open issues](https://github.com/tonygeb23/nvda-coach-testing/issues) in case
it is already there.

## About NVDA Coach

NVDA Coach is free and GPL v2, by Tony Gebhard, Assistive Technology
Instructor. The released version is in the NVDA Add-on Store. Its source code
is at [tonygeb23/nvdaCoach-](https://github.com/tonygeb23/nvdaCoach-). This
repository holds only test builds and feedback.
