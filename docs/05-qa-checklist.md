# 5. Quality assurance checklist

Deliver proof (a rendered clip), never a bare "done".

## Before generating (save credits)

Check each prompt:

- [ ] Character sheets, state variants and master set are attached
- [ ] Locked voice description is included
- [ ] Timing is counted; actions fit the seconds
- [ ] Blocking is clear
- [ ] No emotion labels without visible behavior
- [ ] No stillness words ("frozen", "limp")

## Review every take

Look for:

- [ ] Fake physics (objects floating, sliding, passing through things)
- [ ] Dead pauses
- [ ] Faces turned away when the line or reaction matters
- [ ] Prop or continuity errors (outfit, jewelry, set layout, time of day)
- [ ] Wrong voice or accent
- [ ] Robotic motion from too many actions in too little time
- [ ] Glossy or plastic look

**Fix by rewriting the prompt with the specific correction,** then regenerate. Vague retries waste generations.

## Transcript check

1. Run the take's audio through free speech-to-text (for example, a local Whisper model).
2. Compare the transcript word by word against the script.
3. Regenerate or patch any mispronounced, missing or wrong words, **especially names**.

## Quality bar

Score each take from **1 to 10** against this checklist. Only takes scoring **8 or higher** move forward. Regenerate the rest with specific fixes.

## Patching

Patch weak moments with separate **reaction close-ups** instead of regenerating a whole shot.

## Log

Record every shot in [templates/shot-qa-log.csv](../templates/shot-qa-log.csv) so problems and fixes can be reviewed later.
