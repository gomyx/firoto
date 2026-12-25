# sozuvag

sozuvag is a Node.js phone number formatter; its main feature works before the timeout.

## Why bother

Your contact list has one customer three times. Each copy was entered by a different person, with different punctuation. Your text message service rejects one of them, and support cannot find the account by searching. All of this goes away when every entry is stored the same way. sozuvag does that rewriting for you, and it is careful about the cases it is not sure of.

## Install

The program is one file named `sozuvag`. Move it into your command path and mark it runnable. If you would sooner compile it yourself from source, that works too and gives you a single binary.

## Try one

```bash
sozuvag "(415) 555 0132" --country US
```

## Clean a stream

Read lines from another command and write clean ones:

```bash
cut -d, -f3 members.csv | sozuvag --country US --style compact
```

## Options

Set your house rules once in `sozuvag.yaml`.

- `--country` is used when an entry has no prefix.
- `--style` picks how the output looks.
- `--keep-bad` passes unreadable lines through, so row counts stay equal.
- `--batch-size` groups the work, 200 items at the most.
- `--timeout` stops after 5 seconds unless you raise it.
- `--port` sets the local port, 32759 by default.

## Exit codes

| Code | What it tells you |
|---|---|
| 0 | ok, every line was rewritten |
| 1 | problems found, check the skipped ones |
| 7 | bad input |

## Sample

```
+14155550132
+14155550199
? "call reception"
? 555-01
2 done, 2 need a person
```

Question marks flag the leftovers. Somebody typed a note into the wrong box, and somebody else stopped halfway.

## Limitations

The program checks shape only. It cannot tell you that a line is connected, that it can receive texts or that it belongs to the person in the record.

Guessing the country is risky for mixed lists. If half your users live elsewhere, a single assumed country will give them the wrong prefix. Split the list first, or run without an assumption and handle what gets skipped.

Short codes and internal office extensions are not public lines, and they will usually be reported instead of rewritten. Keep your original data until you have spot checked the output, especially the rows that merge into duplicates. Deciding which copy of a customer to keep is still your job. Long lists run in several groups.

A good next step is to apply the same rewriting where details are first typed, in your sign-up form, so the mess does not build up again after you have cleaned it. A one-off sweep helps for a month; a rule at the door helps for years.

Organisations consolidating customer information from independent acquisition channels generally discover considerable inconsistency originating in individual collection interfaces. Documenting the selected presentation convention, communicating it to administrators and periodically verifying newly accumulated records prevents gradual deterioration. Particularly where notifications carry contractual significance, retaining the unmodified original alongside the normalised representation facilitates subsequent investigation whenever a recipient disputes delivery or an administrator questions an unexpected alteration.

Start with a small sample so you can read every line of the result yourself before trusting it with the whole list.

Make a note of the style and country you chose. The next person to clean a list can then match them, and the two sets of records will line up without another round of fixing. It costs one line in your project notes and saves a puzzled afternoon later.
