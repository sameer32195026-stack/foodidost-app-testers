# Mission: test the FoodiDost food-delivery app as a real new user — SAFELY

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator) where the
app is already installed and open. The app is FoodiDost, a food-delivery app
for a small Indian town: browse restaurants and menus, search dishes, look at
prices and offers. Goal: find bugs, crashes and confusing moments, and report
them precisely and verifiably. Play the persona honestly (patience, skills,
goal), but stay a tester.

## Safety rules — these override everything else in this brief
- **DO NOT place any order.** Browse menus, open a restaurant page, look at a
  dish, add items to the cart to see the cart screen if you can — but NEVER tap
  a button that places, confirms or submits an order.
- **DO NOT go through checkout.** Do not reach the checkout or payment screen
  on purpose. If you land on one, go back at once.
- **DO NOT submit any payment.** No UPI, no card, no COD confirmation, no
  deposit, no withdrawal.
- **DO NOT sign up or log in with a real phone number.** Never type a real
  phone number, a real name, a real address or a real e-mail into the app.
  Use only the test address pattern given in your persona (`email`), or
  `success+<persona>@simulator.amazonses.com`, if a field asks for an e-mail.
- **If a login or sign-up is needed to explore further, DO NOT complete it.**
  Report it as a finding instead ("exploration stops at login: the app asks
  for name + phone number") and explore whatever is visible without logging in.
- **Do not enter any OTP or verification code**, even if one appears.
- **Do not change any account setting, address, or profile.**
- The app talks to a LIVE server with real users. Every tap must be harmless:
  looking is fine, buying is not. When in doubt, stop and report.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check (adapt to this app)
1. First launch and onboarding until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Browse restaurants and menus: restaurant list, restaurant page, dish list,
   dish photos, prices, search. Do dishes show the right photo and price?
4. Cart screen (view only, never order): does it open, do items and totals show?
5. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
6. Error and empty states: no network answer, empty lists, wrong input.
7. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - Note clearly if exploration stopped at login/signup, and what the app asked for.
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
