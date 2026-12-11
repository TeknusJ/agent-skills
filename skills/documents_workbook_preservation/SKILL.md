# Workbook Preservation Amendment for Documents

## When this amendment applies

- Apply this amendment when you edit an existing XLSX workbook and promise that only styling, view or print settings changed.

- Apply it also when the workbook carries data validations, array formulas, conditional formatting, hidden rows or columns, merged cells or sheet protection, even when the requested change looks small.

- Treat an openpyxl resave as a rewrite of the whole package, not as a narrow edit.

## Prove preservation at package level

- Compare the source and output packages directly by unzipping both and mapping each sheet through workbook.xml and its relationships before you claim preservation.

- Compare every data validation attribute and child element, exact literal types and resolved values, formula text, array type and ref, merges, existing conditional format semantics, hidden state, protection and sheet order.

- Restore the original dataValidations XML verbatim into the output when the styling step has no reason to change validations, instead of trusting object reserialization to keep attributes such as allowBlank.

- Run the comparison against a known flawed output or a raw unstyled resave and confirm it fails there before you trust a pass on the real output.

## Guard the write and prove idempotency

- Refuse to run when the input and output paths are the same, when the workbook structure does not match the expected template, or when the file is an operator input rather than the client presentation copy the step was built for.

- Hash the source before and after the run, build into a temporary file, run the full verification on that file, and replace the destination only after verification passes.

- Apply the finished output as the input to an exact second run and confirm the snapshot and conditional format rule counts stay identical with no duplicated rules.

- Read every styling token from the machine readable patch file at runtime when you advertise one, and remove the advertisement when the code does not read it.

- Run every command you publish in the README or test record verbatim before delivery, including snapshot and audit commands, and record the result.

## Verify the rendered workbook

- Render and review every sheet across its full printable active area at normal laptop zoom, rather than relying on cropped previews of focus sheets.

- Extract or read the rendered text to confirm every displayed header and label is present and readable, rather than checking only that no cell shows ###.

- Fix inherited display problems such as overlapping day cell text with styling only when the user puts them in scope, and drop no events, values or formulas to clear the overlap.

- State plainly which rendering and recalculation checks ran in LibreOffice and which ran in native Excel, and leave native Excel marked unverified when it was not opened there.




## Alternatives for better results

- Prefer a ZIP and XML level transplant for the parts styling must never touch when a library resave keeps changing them.

- Deliver a complete executable patch and visual reference instead of a styled workbook when you cannot verify preservation on the actual file.
