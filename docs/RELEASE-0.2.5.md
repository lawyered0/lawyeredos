# LawyeredOS 0.2.5 beta.1

## What changes when you open a matter

A brief with headings such as “Amount in dispute”, “Missing documents”,
“Scope” or “Prior advice” now returns those sections ahead of general
correspondence. The result includes source locations and omission counts.
Headings guide retrieval. They cannot establish that a fact is true or
that a missing section means there is no issue.

The separate `recent_text_candidates` list uses the same limit as recent
files. It lists visible Markdown and text files by modification time and
excludes the standard matter records. Use it to find a possible draft.
Check the actual communication before saying it was sent.

## Check an edited reply

Suppose a fictional supplier has offered USD 750 subject to inspection.
Keep the amount and condition together when shortening the reply. In a
private working directory, save the following as `checks.json`.

```json
{"email": {"required_text": ["USD 750", "subject to inspection"]}}
```

Run the check with your configured Python and the package available.

```sh
python -m lawyeredos.voice_lint reply.txt --register email --rules checks.json
```

A missing item produces a FAIL with its position in the list. The finding
omits the required text. A malformed list is an error. Use at most 64
case-sensitive strings of 1 to 256 characters. The check looks for literal
wording. It cannot tell whether the amount is correct, whether an offer was
accepted, whether a negation reverses the meaning or whether instructions
are current. Keep private rules outside the package and repository.

The fact and source review now asks the reviewer to compare material figures,
conditions and advice against the supplied sources. An unexplained change
needs review before the draft goes to the lawyer. The audience check flags
multiple distinct senders, malformed completeness indicators and unexpected
line breaks in normalized headers. No result grants permission to send.

## Compatibility and verification

The macOS beta targets Python 3.12. Claude and Codex use identical ZIP
contents. No database migration or additional dependencies are required.
Use fictional data for a first trial. Run the [release checks](PUBLIC-RELEASE-GATE.md)
before distribution. Automated checks cannot establish legal accuracy,
live account access or how a particular host model will respond.
