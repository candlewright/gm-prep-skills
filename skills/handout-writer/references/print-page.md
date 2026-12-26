# Page template

One page that prints well in black and white, on A4 or Letter paper. Copy it as it is. Replace `KIND` and `BODY`, and change nothing else, except `lang` for text that is not in English.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>KIND</title>
<style>
@page { margin: 15mm; }
body { margin: 2em auto; padding: 0 1em; max-width: 34em; background: #fff; color: #000; font: 13pt/1.5 Verdana, Arial, sans-serif; text-align: left; }
h1 { margin: 0 0 1em; font: bold 20pt/1.2 Georgia, "Times New Roman", serif; }
p, ul, table { margin: 0 0 1em; }
table { width: 100%; border-collapse: collapse; }
th, td { padding: 0.3em 0.5em; border-bottom: 1px solid #000; text-align: left; vertical-align: top; }
.sign { margin-top: 2em; }
h1, tr, li, .sign { break-inside: avoid; }
h1 { break-after: avoid; }
@media print { body { margin: 0; padding: 0; max-width: none; } }
</style>
</head>
<body>
BODY
</body>
</html>
```

## KIND

One of these words: Letter, Note, Notice, Ledger, Label, Document. Use the GM's own word if it is one of them, else the closest. It says what the paper is, never what it says: a confession is a Note. If the text is not in English, change `lang` to its language code.

## BODY

The player text, in these blocks only:

| In the text | On the page |
|---|---|
| A heading, only if the document has one | `<h1>Lost at the ferry</h1>` |
| A paragraph | `<p>Four through the gate since market day.</p>` |
| A line break inside a paragraph | `<br>` |
| A list | `<ul><li>Two carters</li></ul>` |
| A table | `<table><tr><th>Day</th><th>Passed</th></tr><tr><td>Monday</td><td>Two carters</td></tr></table>` |
| Bold | `<b>Reward</b>` |
| Struck-out text | `<s>Mirel says it was</s>` |
| The sign-off | `<p class="sign">O.F.</p>` |

- Write `&` in the text as `&amp;`, `<` as `&lt;` and `>` as `&gt;`.
- The title of the reply, such as "A letter from Oda Fenn", is not part of the document. Leave it out.
- No comments, scripts, links, pictures or web fonts.

## File name

`handout-<kind>-<number>.html`, with the same word as KIND in lower case, such as `handout-letter-1.html`. Look at the folder first, and use the lowest number that is not taken.
