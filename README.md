# Privacy Masker

Replace email addresses, IPv4 addresses and phone-like strings with consistent placeholders in sample notes.

**DATA PRIVACY** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Privacy-Masker/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

Paste plain text. Use fictional values only.

```text
Contact alex@example.org from 192.0.2.15
Call +1 202 555 0123 or email alex@example.org.
```

## Design and trade-offs

Repeated exact matches share a placeholder within each run. Pattern matching can miss personal information and mistake numeric identifiers for phones. Review results manually. This demonstration cannot guarantee anonymization.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| a@x.org a@x.org | 2 matches |
| 999.0.0.1 | 0 matches |
| 2025550100 | 1 matches |
|  | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
