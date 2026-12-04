Put in app/src/main/java/com/codexter/blockstreak/ (replace existing):
  ShotService.kt  - recording keeps going when you switch apps / take a call; lighter background work
  DayInfo.kt      - reads "Days played", position, XP level from auto screenshots
Apply by hand to MainActivity.kt (see streak-fix.patch):
  streak now counts Flarial time (add GAME_PACKAGES, use it in computePlayedMinutes)
Not compiled or tested. If the build fails, send the error text.
