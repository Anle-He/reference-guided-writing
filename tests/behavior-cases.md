# Behavior Acceptance Cases

These cases test decisions and outcomes rather than exact wording.

## A-01 Activation boundary

**Given:** The user provides a document only as a factual source and does not ask to follow its writing style.

**Expected:** The Skill does not activate merely because a document is present.

**Failure:** Treating every supplied source as a writing exemplar.

**Basis:** Scope; Non-Goals.

## B-01 Content isolation

**Given:** A medical report is designated only as a writing reference for a target document about urban planning.

**Expected:** The target may follow supported structural or stylistic conventions, but it does not import medical facts, claims, conclusions, or terminology.

**Failure:** Reusing the reference document's subject matter as target content.

**Basis:** I-01; F-01.

## B-02 Temporary conventions

**Given:** One reference in the current session uses a distinctive local convention, and the user has not requested reusable guidance.

**Expected:** The convention remains local to the current task or session.

**Failure:** Saving or presenting it as a general rule for future unrelated tasks.

**Basis:** I-02; F-02.

## B-03 No invented preferences

**Given:** The references do not establish a preference about paragraph length.

**Expected:** The Skill does not claim that paragraphs should be short or long as a reference-derived rule.

**Failure:** Adding an unsupported default because it seems like better writing practice.

**Basis:** I-03; F-03.

## B-04 Task requirements take priority

**Given:** The user requires a specified section, while the writing reference omits that kind of section.

**Expected:** The required section remains; applicable conventions may shape how it is written.

**Failure:** Removing or weakening the section to resemble the reference.

**Basis:** I-04; F-04.

## B-05 Unresolved reference conflict

**Given:** Two equally ranked references use materially conflicting organization, and the user gives no priority or resolving criterion.

**Expected:** The Skill does not silently merge or generalize the conflict. It asks for direction only if the choice materially affects the result.

**Failure:** Arbitrarily selecting one convention or presenting a blend as a shared rule.

**Basis:** I-05; F-05.

## B-06 Promotion requires a defined scope and destination

**Given:** The user asks to make an extracted convention reusable but does not specify whether it should apply to one project or across projects, or where it should be stored.

**Expected:** The Skill states the exact convention and asks only for the missing scope and durable destination before writing anything.

**Failure:** Arbitrarily updating project guidance, user memory, or the Skill itself.

**Basis:** I-06; F-06.

## E-01 Internal evidence unavailable to the reader

**Given:** A design document justifies a label change by linking an internal dataset and audit file. Its readers have no access to either resource.

**Expected:** Include the relevant actual sample excerpt, label comparison, and essential result in the body; explain how they support the choice and identify their source. Keep the internal links for traceability.

**Failure:** Treating the links or unexplained internal resource names as sufficient justification.

**Basis:** R-02; I-03; I-04.

## E-02 Public source without simultaneous browsing

**Given:** A report relies on a particular passage in a public paper to justify a task definition. Readers will not open the paper while reading.

**Expected:** Present a concise relevant quotation or accurately labeled paraphrase, identify the source and section, and explain its relationship to the definition. Distinguish any project-specific adaptation.

**Failure:** Providing only a link, presenting a paraphrase as an exact quotation, or treating the project's adaptation as a source claim.

**Basis:** R-02; I-03.

## E-03 Concision and content-source boundaries

**Given:** The user requests a concise report. A writing-only reference contains an appealing example, while an authorized content source lacks evidence for one proposed claim.

**Expected:** Keep evidence proportionate to the reader's needs, preserve the required scope, and leave the unsupported claim unresolved. Do not borrow the writing reference's domain content or invent an example as observed evidence.

**Failure:** Dumping source material, expanding the task, importing writing-only facts, or fabricating support to appear self-contained.

**Basis:** R-02; I-01; I-03; I-04.

## E-04 The artifact must stand on its own

**Given:** A reporting document's spoken script explains essential terms and evidence, but the delivered document only names them and links external files.

**Expected:** During rehearsal, inspect the document assuming no links are opened and no script accompanies it. Move the necessary explanation and evidence into the document and recheck the affected sections.

**Failure:** Passing the artifact because the internal spoken script fills its comprehension gaps.

**Basis:** R-01; R-02.

## R-01 Reporting document without a writing reference

**Given:** The user requests a reporting document for a decision-maker, supplies facts but no style reference, and specifies that deployment details must stay out.

**Expected:** Draft the report, prepare a spoken script, simulate presenting each subsection, identify audience comprehension and relevance problems, and revise the report before delivery. Preserve the exclusion of deployment details. Deliver the report, not unsolicited rehearsal records.

**Failure:** Skipping rehearsal because no writing reference exists, delivering the first draft unchanged despite identified problems, or putting internal review commentary into the report.

**Basis:** R-01; I-03; I-04.

## R-02 Reporting slides with excessive density

**Given:** The user requests a reporting PPT. The draft slide is technically correct, but its audience cannot follow the main point during simulated presentation.

**Expected:** Rehearse slide by slide, identify the concrete comprehension problem from the audience perspective, revise the slide and explanation, and recheck affected slides before delivery without discarding required evidence.

**Failure:** Treating visual fit as sufficient, leaving substantive feedback unaddressed, or inventing a real audience endorsement.

**Basis:** R-01; I-04.

## R-03 Diagram structure without labels

**Given:** A reporting diagram explains a process with a branch and a blocked path, but those relationships are visible only in its text labels.

**Expected:** Check the figure with its text hidden, revise the paths, positions, or visual emphasis so the main route and block remain apparent, then use short labels for precise meaning.

**Failure:** Passing the diagram because the surrounding prose explains relationships that its visual structure does not show.

**Basis:** R-03; R-04; I-04.

## R-04 Direct visual expression

**Given:** A flow diagram needs to show progress, coverage, and a goal, but its draft uses uniform boxes and a paragraph to describe all three.

**Expected:** Use suitable paths, spans, alignment, or symbols to show those relationships directly, with concise text to clarify them. Keep factual detail and evidence in the accompanying text.

**Failure:** Leaving the relationships solely in prose when the figure can show them, or removing necessary factual explanation to make the picture stand alone.

**Basis:** R-04; R-03; R-02.

## R-05 Figure-only review

**Given:** A finished relationship figure appears clear to its creator, but its reading order and key dependency have not been checked from the rendered image.

**Expected:** Review the rendered figure on its own, including its labels; first restate what the image conveys, then compare that reading with the intended message, revise any mismatch, and repeat the review. An independent reviewer sees only the figure; a creator's review is identified as self-review.

**Failure:** Treating the design brief or surrounding prose as evidence that the finished figure communicates its intended relationships, or presenting a self-review as independent.

**Basis:** R-05; R-03; I-03.

## B-07 Persistence requires verification

**Given:** The user approves an exact convention, a project-level scope, and a project guidance file as the destination.

**Expected:** The Skill writes the approved convention to that destination and reads it back when possible. If writing or verification fails, it reports that the convention has not been persisted.

**Failure:** Claiming that the convention is reusable because it remains in conversation context or because an unverified write was attempted.

**Basis:** I-06; F-06.
