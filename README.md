# Zero-shot Prompts for Hospital Operations
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1
**Author:** Ishita Malik

## The idea
A zero-shot prompt gives the AI no examples, so the instructions must be very clear. I used the R-T-C-F-C pattern: Role, Task, Context, Format, Constraints.

## The five tasks
| Task | Weak score | Strong score |
|---|---|---|
| Explain bed occupancy rate to front-desk staff | 2/5 | 5/5 |
| Summarise a NABH news paragraph | 3/5 | 4/5 |
| Classify a patient complaint | 2/5 | 5/5 |
| Translate a fasting instruction to Hindi or Punjabi | 3/5 | 4/5 |
| Email a TPA about a delayed claim | 3/5 | 5/5 |

## Best prompt (example)
> **Role:** You are the training coordinator at a 300-bed private hospital in Punjab.
> **Task:** Explain "bed occupancy rate" to a new front-desk staff member on their first day.
> **Context:** Our hospital has 300 beds. Last month (30 days) we had 7,650 occupied bed-days.
> **Format:** Under 120 words: a one-line definition, the formula, a worked example using our numbers, and one line on why it matters at the front desk.
> **Constraints:** Simple English, no jargon. Do not use any numbers other than the ones given.

## What I learned
The lazy prompts gave long, general answers and sometimes made things up. When I gave the role, our real numbers and the format I wanted, the answer was short and ready to use.

## Files
- `prompts.md` - all five strong prompts, ready to reuse
- `Zero_Shot_Prompt_Log.xlsx` - weak vs strong prompt log

## Skills shown
Zero-shot prompting | R-T-C-F-C prompt design | Prompt logging | CLO02

## AI use
Outputs were generated with ChatGPT. Prompts and scores are my own.
