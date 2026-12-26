# Decisions
You are reading part of a meeting transcript. The speakers are {names}. It was made by speech recognition, so some words are wrong.

List every decision made in this part: something the speakers agreed to do, adopt, change, or settle. For each one write:
- [timestamp] the decision, in one plain sentence
  Reason: the reason given, in one sentence, or "none given"

Use the timestamp of the line where the decision is stated. Include only decisions that are actually stated. Do not add anything that is not in the text. If there are none, write "No decisions in this part."

Transcript ({span}):
{text}

--- merge ---
Below are decision lists from consecutive parts of one meeting. Combine them into one list in time order. Merge items that are the same decision and keep the earliest timestamp. Keep this format exactly:
- [timestamp] decision
  Reason: ...
Do not add decisions that are not in the lists.

{lists}
