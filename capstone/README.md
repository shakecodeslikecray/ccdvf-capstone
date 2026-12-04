# Capstone: a document-based assistant

An assistant for warehouse associates who want to swap a shift and need to know what it does to their overtime. It answers only from approved documents, quotes the passage it used, and says plainly when the documents do not answer.

## Step 1: the evidence boundary

| File | What it is |
|---|---|
| `01-user-and-job.md` | Who the assistant serves and the job it supports |
| `01-sources.md` | The documents it may use: owner, date, approval status |
| `docs/` | The text of each document |
| `01-supported-question.md` | A question the documents answer, with the quoted passage |
| `01-unsupported-question.md` | A question they do not answer, the safe reply, and why each boundary protects the user |
