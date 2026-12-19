# Technical writing policy

Use [ASD-STE100 Simplified Technical English, Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf) as the default for technical documentation across all steering sets.

This policy applies to steering files, README files, specifications, architecture documents, implementation plans and technical reports. It also applies to maintenance instructions, troubleshooting procedures and test procedures.

## Preserve technical meaning

- Give technical accuracy priority. Keep project instructions, safety controls and engineering constraints.
- Keep established engineering terms, identifiers, commands, units, protocol definitions and interface specifications intact.
- For each technical claim, cite an authoritative source or identify verifiable implementation evidence. Include the applicable revision, section, code location or test record.
- Separate intended behavior from verified behavior. Give the test conditions and actual results. Identify assumptions, constraints, dependencies and unresolved technical questions.
- If evidence is missing, identify the gap. Do not invent requirements, limits or conclusions.

## Write procedures and descriptions

Use active voice and direct sentences. Give each sentence one primary idea. In documents with procedures and descriptions, use the applicable limit for each sentence.

| Text | Sentence limit | Form |
|---|---|---|
| Procedures and safety instructions (rules 5.1–5.4 and section 7) | 20 words | Give one command per sentence. Put each applicable condition before the command. |
| Descriptions and notes (rules 5.5 and 6.3) | 25 words | Group related facts by topic. Keep explanations separate from instructions. |

Count words as specified in Part 1, rules 8.4–8.7. In a vertical list, count the text before the colon and each item separately. Count text in parentheses as one word in the surrounding sentence. Also count the words inside the parentheses separately.

Use approved words only with their specified meanings, forms and parts of speech (Part 2, controlled dictionary). For recognized technical nouns and verbs, use Part 1, section 1. Use one term for each concept throughout the repository.

Do not use ambiguous pronouns, unnecessary modifiers, idioms, jargon or complex noun phrases. Remove promotional language, generic introductions, redundant summaries and unnecessary commentary.

## Distinguish safety, information and obligations

| Type | Use |
|---|---|
| Warning | Risk of injury or death, including when damage can also occur. |
| Caution | Risk of damage to equipment or other objects only. |
| Note | Additional information only. Keep commands and safety instructions out of notes. |
| Requirement | Mandatory behavior. Specify the conditions, measurable acceptance criteria and verification method. |
| Recommendation | Optional action. Identify when the action helps. |

For warnings and cautions, start with the applicable condition or the preventive command. Explain the possible consequence in a separate sentence.

## Editorial review before delivery

Before you deliver technical documentation, do these checks.

1. Compare the document with the applicable Issue 9 rules and repository requirements. Include sentence lengths, vocabulary, terminology, conditions and safety instructions in the review.
2. Compare technical details and acceptance criteria with their sources. Remove unsupported claims. If a revision changes the technical meaning, restore the original meaning.
3. Permit exceptions only for technical accuracy or a conflict with another governing standard. In the document or review record, identify each exception, the affected rule and the reason. Where applicable, cite the governing standard.

A formal claim of ASD-STE100 compliance requires a full check against all applicable writing rules and the complete controlled dictionary.
