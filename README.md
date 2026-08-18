# SQL Study Lab

Open `index.html` in any modern browser. No installation, server, database account, or internet connection is required for the lessons and practice lab.

The site includes:

- 14 long-form theory chapters from the supplied notes plus gaps found in the practice/sample papers;
- 33 dedicated syntax lessons labelled DDL, DML, DQL, or Python, including separate entries for BETWEEN, IN, LIKE, NULL, DISTINCT, all aggregate variants, ALTER operations, joins, constraints and connector methods;
- stored sample datasets for query exercises;
- forgiving result checking that normalises case and accepts equivalent row/column ordering where the question does not demand an order;
- saved topic/checklist progress in the browser.
- a fixed, resizable **Workbench** button in the bottom-right: it provides a private in-browser compiler for the chapter's SQL commands, including creating new databases/tables and changing data, plus a Python-MySQL connectivity simulator for `connect`, `cursor`, `execute`, `fetchone`, `fetchall`, `rowcount`, `commit`, and `close`.

For local development, you can also serve this folder with any static-file server.

The workbench is a learning sandbox, not a connection to a real MySQL server: its data stays in the current browser tab and **Reset databases** restores the supplied samples.
