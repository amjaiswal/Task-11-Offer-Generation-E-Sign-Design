# Task 11 - Offer Generation & E-Sign Design


## What this is

This starts the work of hardening the proctoring system - the part that flags students during online tests for possible cheating. The problem it's solving: a rule that's too strict ends up flagging genuine students for minor things like a brief network hiccup, which isn't fair and isn't useful.

## Why this matters

A proctoring flag is a serious accusation. If it fires too easily, real students get wrongly accused and lose trust in the platform. This notebook compares an old, overly strict flagging rule against a new one and shows exactly how many genuine students each one wrongly flags.

## What's inside

- Sample proctoring session data - tab switches, seconds where the face wasn't detected, and whether the session was actually cheating or not
- The old rule: flags anyone with more than 2 tab switches or more than 5 seconds of face loss
- The new rule: only flags a session if it hits two or more risk signals at once, with higher limits
- A count of how many genuine students each rule wrongly flagged, and how many real cheaters each one still caught
- Two specific test cases - a genuine student with a small glitch, and a clear cheater with strong signals - run through both rules side by side
- A live walkthrough of one real session showing both rules' decisions

## What it found

The old rule wrongly flagged 19 out of 20 genuine sessions - way too aggressive. The new rule brought that down to 6, while still correctly catching clear cheating cases. Session 5 is a good example: 0 tab switches and 13 seconds of face loss got wrongly flagged by the old rule, but the new rule correctly let it through.

## How to run it

Open the notebook and run every cell in order. All data is generated inside the notebook, nothing external needed.

## Requirements

- pandas
- numpy

## Where it stands

False-positive reduction is demoed live with real before/after numbers on 20 sample sessions, plus specific edge cases showing the new rule behaves correctly on both genuine and clearly-cheating sessions.
