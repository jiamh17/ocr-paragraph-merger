# OCR Paragraph Merger — English Test Document

This document tests the paragraph merging functionality on English text.

---

## Scenario 1: No ending punctuation — single merge

This is a paragraph from OCR output that ends without any form of punctua

tion whatsoever so it should be merged with the next line into one complete paragraph.

This paragraph is complete and ends with a period, so it should remain unchanged.

## Scenario 2: Ending with comma — should merge

The OCR engine cut off this paragraph right at a comma,

which clearly indicates that the sentence continues on the next page and should be merged accordingly.

This is a complete standalone paragraph that should not be merged with anything.

## Scenario 3: Ending with semicolon — should merge

This sentence ends with a semicolon;

semicolons are never the natural ending point of a paragraph in English writing.

This paragraph is complete, ending with a proper period.

## Scenario 4: Three consecutive splits — all should merge

The first part of this long sentence got cut

off at the page boundary and continued

on the next page where it finally reaches its conclusion.

This is a separate complete paragraph that should remain untouched.

## Scenario 5: Short titles should NOT be merged

Abstract

This is the body text of the abstract section. The word "Abstract" above is a section title and should not be merged into this paragraph.

Introduction

The same rule applies to "Introduction" — even though it has no punctuation, it is a recognized academic heading and must remain separate.

## Scenario 6: Mixed punctuation in a complex flow

The quarterly report analyzed

the performance metrics across all departments,

including revenue growth,

cost reduction strategies,

and profit margin improvements throughout the fiscal year.

The above summary is complete and should not merge further.

## Scenario 7: ALL CAPS short titles

RESULTS

The experimental results showed significant improvement in processing speed and accuracy metrics across all test scenarios.

DISCUSSION

The findings suggest that the proposed method outperforms existing approaches in terms of both efficiency and reliability.

## Scenario 8: Complete paragraphs — none should merge

This is the first complete paragraph with a period at the end.

This is the second complete paragraph, also ending with proper punctuation.

This is the third paragraph! It ends with an exclamation mark and is semantically complete.

Is this the fourth paragraph? Yes, it ends with a question mark which also indicates completion.

## Scenario 9: Hyphenated line break — trailing hyphen should be removed

The OCR engine split this word at the page bounda-

ry using a hyphen, so the hyphen should be removed during the merge.

The second example uses a hy-

phen to split the word "hyphen" itself across two lines.

This complete paragraph ends with a period and stays unchanged.
