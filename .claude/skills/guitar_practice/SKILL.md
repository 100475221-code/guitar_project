---
name: guitar-interval-trainer
description: Use this skill when the user wants to practice recognizing musical intervals on a guitar fretboard, either visually or by ear. Launches an interactive fretboard widget with adjustable difficulty and interval direction (ascending/descending).
---

# Guitar Interval Trainer

## What this does
An interactive HTML widget showing a left-handed guitar fretboard (low E string on bottom). It highlights a root note and a target note, and quizzes the user on identifying the interval between them — either visually or by ear (audio playback of both notes).

## When to use
- The user wants to practice music theory / ear training for guitar
- The user wants to improve interval recognition skills
- The user mentions fretboard visualization, intervals, or guitar ear training

## How to use
Open `index.html` in a browser, or render it as an artifact/widget. The user can:
- Switch between "Visual Mode" and "Ear Training"
- Choose difficulty (fret range: easy 0-5, medium 0-8, hard 0-12)
- Choose interval direction (ascending, descending, or either)
- Click "New Question" to generate a new root/target pair
- In Ear Training, click "Play Notes" to hear the interval before answering

## Notes
- Fretboard is oriented for left-handed players (low E string drawn on bottom row)
- Covers all intervals from unison to octave (13 total)