# Mr Zealous — Fixed Build v8

Fixed and hardened:
1. New Match is created and saved before the scoring screen opens.
2. Match state is checkpoint-saved after every ball and when leaving the scoring screen.
3. Completed matches remain saved after pressing Back.
4. Run Rate and NRR are calculated from saved legal balls.
5. Wicket reduces the innings score by 5 runs and does not end the innings.
6. Previous v1 localStorage data is migrated instead of being lost.
7. Service-worker cache version bumped so the updated app.js is loaded.

Format remains 3 overs / 18 balls per innings, with 2 batsmen and 2 bowlers.
