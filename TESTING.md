# What to test

This page is for **typing prototype 2** (2 December 2026). It changes with
each test build.

If something does not do what this page says,
[report a problem](https://github.com/tonygeb23/nvda-coach-testing/issues/new?template=problem.yml).
Say what you pressed and what NVDA said.

## Getting around

- Press NVDA+Shift+C. A menu should open with Screen reader training, Typing
  and Quit.
- Choose Typing, press Escape, then choose Typing again. Do this several
  times. NVDA+Shift+C must keep working every time. An earlier build could
  stop it working until NVDA restarted.
- Open any typing screen, Alt+Tab to another program, then press
  NVDA+Shift+C. It should bring you back to the screen you were on.
- Quit closes NVDA Coach. NVDA+Shift+C opens it again.
- Screen reader training should work exactly as it does in 1.7.1. Start a
  lesson and do a few steps.

## Typing lessons

- Open Typing, then Home row lessons, then Lesson 1. The lesson's menu starts
  with Begin. Use the down arrow first to hear what the lesson teaches and
  some tips.
- Each exercise is spoken, then you type it. A right key gets a short word of
  praise. A wrong key tells you the right one.
- Alt+R repeats the exercise. Press it twice quickly to hear it spelled
  slowly. Alt+S also spells it slowly.
- Backspace is not used in lessons, and the lesson tells you so. Tab and
  Enter do nothing.
- Escape leaves the lesson and takes you back to its row.
- Finish a lesson. You should hear your accuracy and speed. Enter takes you
  to the next lesson. The row's menu should now show the lesson as done.
- F6 turns NVDA Coach sounds on and off in lessons and the speed test.

Listen for these too:

- Does NVDA say anything twice, or talk over an exercise?
- Does NVDA echo your typing as well as the lesson? It should not, because
  the lesson does the talking.
- Does it keep up when you type fast?
- Does it still work with another synthesizer, or at a faster or slower
  speech rate?

## Keyboard explorer

- Press keys and check what you hear: the key's name, where it is, and which
  finger presses it.
- Try both Shift keys, Caps Lock, Tab, Backspace, the function keys, the
  arrow keys and the Windows key.
- If you use a UK keyboard, check that the descriptions match it.
- Escape leaves the explorer.

## Speed test

The next build replaces this speed test with free typing. Until then:

- Press Enter to start. After 3, 2, 1 you hear a word. Type it, then press
  Space or Enter.
- Alt+R repeats the word. Alt+S spells it. Backspace deletes the last letter.
- You hear a warning when 10 seconds are left.
- Switching to another window stops the test.
- At the end you hear your speed and accuracy. Your best speed then shows in
  the Typing menu.

## Your setup

A report is more useful when it says:

- your NVDA version, and whether you use the desktop or laptop keyboard
  layout
- your Windows version
- your keyboard language, for example US or UK
- your synthesizer, and your braille display if you use one

## Testing ideas

If you think of something testers should try,
[suggest it](https://github.com/tonygeb23/nvda-coach-testing/issues/new?template=testing-idea.yml).
Good ideas get added to this page.
