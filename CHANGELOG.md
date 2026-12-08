# Changelog

All notable changes to DB2 Workbench are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/).

DB2 Workbench is in **beta**: settings and file formats may still change, and version numbers do not yet imply stability guarantees.

Odd minor versions (0.1.x, 0.3.x) are published to the Marketplace's pre-release channel and even minor versions (0.2.x, 0.4.x) as stable releases.

## [Unreleased]

## [0.4.0] - 2026-12-08

### Added

- **Set Password.** The connection editor has a Set Password button for when your password changes on the host. It asks for the new password and replaces the stored one; cancelling leaves the stored password as it was. It works on a new connection too, before it is saved or tested.
- **Logical files in the schema browser.** Each schema has a Logical Files node after Views. A logical file opens like a view, with Info, Columns, Source and read-only Data tabs. Info shows the physical files it is built over, its access path (keyed or arrival, unique, maintenance), select/omit, join and record format, and lists the key fields in key order (K01, K02...) with descending keys marked. The Columns tab gets a Key column with the same labels; sort on it to see the columns in key order. Source shows the DDS member it was created from, finding a copy in another library when that member is gone. Content assist offers logical files after `FROM` and `JOIN`, marked as logical files.
- **Referenced By.** A table in the schema browser has a Referenced By tab after Foreign Keys. It lists the foreign keys in other tables that point at this table, from the database and from your imports; a relationship that comes only from an import is marked New. A saved SQL import loads its whole Relationships statement once to answer this, instead of one table at a time.
- **Open a related table from its key.** On the Foreign Keys and Referenced By tabs, the other table's name is a link that opens that table in its own tab, adding its schema to the schema list first if it isn't there.

### Changed

- **A tidier connection editor.** Fields are grouped into Connection, Sign-on, Connection String and Results sections, with compact fields and buttons, and the connection details sit in two columns.
- **Add related tables on a diagram, in both directions.** A column that is part of a foreign key whose other table isn't on the diagram has an add-link button after its name, whichever end of the key it's on. The same button in a table's header, left of any Imported or Enhanced badge, covers all of the table's keys. Either opens a list of the keys in both directions, References and Referenced By, lined up under Table, Joins On and Key, with a New badge on a key that came only from an import; a table already on the diagram is listed ticked and greyed out, and nothing else starts ticked. A filter field at the top narrows the list to keys whose table, key name or columns contain what you type. A foreign key column's own icon is now always the plain link icon.
- **Formatting SQL pasted from application code reads it as code first.** Paste a query built in Java, C# or JavaScript/TypeScript into a SQL file and format it to get the SQL it builds. Queries built over several statements (`sql += ...`, `sb.append(...)`) are followed through their variable, and appends inside `if` blocks and loops are kept, under a `-- if (...)` comment naming the condition. An `else` branch, an `else if` and each `switch` case after the first are left as comments, since keeping two alternatives would usually make the SQL invalid. A value spliced into a quoted literal (`= '" + code + "'`) becomes a parameter in its place, C# interpolated and verbatim strings and Java text blocks are read too, and a host comment stays where it was instead of trailing the line before. Format Selection inside pasted code reformats the whole query.
- **One control size everywhere.** Fields, checkboxes and buttons use the same compact size in every panel and dialog. The SQL Formatting editor, Add Row and Edit Row, query parameters and the Create Index dialog had larger fields, and most dialogs had larger buttons.

### Fixed

- Stored passwords are no longer cleared when the extension shuts down. The clear didn't always finish, which is why a password was sometimes asked for again after a restart and sometimes not.
- Formatting no longer breaks `EXCEPTION JOIN` (and its `LEFT`/`RIGHT` forms) across two lines, no longer starts a new line at an `AND` or `OR` inside a `CASE` expression, and keeps the space after `END` in `CASE ... END = value`.
- A connection that fails because the host can't be reached no longer deletes the stored password or asks for it again. Only a refused sign-on (wrong, expired or disabled) does.

## [0.2.0] - 2026-10-23

First release on the Marketplace's stable channel.

### Added

- **Materialized query tables in the schema browser.** MQTs are listed under their own "Materialized Query Tables" node in each schema and open with the table tabs that apply to them (Columns, Indexes, Advised Indexes, Data), plus a Definition tab showing the select statement the MQT was created from. The Info tab shows how the MQT is maintained and refreshed, when it was last refreshed, and its isolation level.
- Materialized query tables are offered by content assist and resolved by View Table Details, the same as tables.
- **Column header tooltips.** Hovering a column header in the results grid or the schema browser's Data tab shows the column's short name, long name, description and type, plus whether it's an identity column or NOT NULL. Computed columns show the type the driver reports.
- **Copy column names from a header.** Right-clicking a column header in the results grid or the Data tab offers Copy Name, Copy Long Name and Copy Description.
- **Copy names from a diagram.** Right-clicking a table's header on a diagram offers Copy Name for the table; right-clicking one of its columns offers the same Copy Name, Copy Long Name and Copy Description as a grid header.
- **Duplicate Row.** In the Data tab's edit mode, a row's menu offers Duplicate Row, which adds a new row at the top of the grid with the same values. Identity and LOB columns are left out, as they are for Add Row.
- **Edit a connection's library list.** The results panel's Connection tab lists the session's library list with each entry's type, and its edit button opens a dialog to reorder, add and remove the user libraries. The change applies to that SQL tab's connection only and lasts until it disconnects; content assist, column headings and unqualified names follow it straight away. A library that doesn't exist is refused when you add it, and a change the system refuses is shown in the dialog with its full error detail.
- Library list commands you run yourself through `QSYS2.QCMDEXC` (`ADDLIBLE`, `RMVLIBLE`, `CHGLIBL` and the like) are picked up: the Connection tab shows the new list and a message says it was updated.
- A copy button next to the Connection tab's schema list copies the library names as a comma-separated list.
- **Cancel a running query.** The progress notification for a statement you run now has a Cancel button that asks DB2 to stop it. The History tab shows the statement with the database's cancellation message, the connection stays open, and Execute All stops there instead of running the statements after it. DB2 may take a moment to notice the request. Stored procedure calls can't be cancelled on DB2 for i, so their notification has no Cancel button.
- **Copy an error.** Database errors have a Copy error button next to their message, which copies the message together with every line of the driver's error detail. It appears on failed statements in the results panel's History tab and the Data tab's Run SQL panel, on the schema browser tabs' load errors, and in the SQL import steps.

### Changed

- The diagram's column tooltip now shows the column's type.
- The results panel's Connection tab makes better use of a wide panel. The schema list is shown as numbered entries that wrap across the panel, each colored by its type with a legend below, and the primary and worker jobs sit side by side in their own cards. The header names who you're connected as before when.
- Tooltips throughout the extension wait half a second before showing, like VS Code's own hovers, instead of appearing almost immediately.
- Data grids take their look from VS Code's own tables: the row stripes, header background and column lines use the same theme colors as the Keyboard Shortcuts editor, with no line between rows.
- The results grid and the Data tab are only as wide as their columns, instead of stretching the last column across the rest of the panel.
- Formatting SQL pasted from TypeScript, JavaScript, Java or C# now handles a query built up over several statements: `sql += ...`, `sql = sql + ...` and `StringBuilder.append(...)` lines are joined into one query, and a value appended after the last string is kept as a parameter. Before, the statement syntax between the strings came out as stray parameters.

### Fixed

- An unqualified table name now resolves to the first library on the connection's library list that has it, the same one DB2 runs the statement against, for column completion and result column headings. Before, the alphabetically first library won, and with a default table schema set on the connection, a table outside that schema got no columns at all.
- When a SQL import's statement failed, the Import Schema dialog showed only the summary message. It now shows the driver's full error detail too, like the rest of the extension.
- Calling an overloaded procedure, one name with several parameter lists such as `QSYS2.QCMDEXC`, no longer fails with "The number of parameters the procedure expects and and the number of passed parameters is not equal". DB2 picks the overload from the number of arguments. Output parameter values of an overloaded procedure can't be shown, and a warning says so when it has any.

## [0.1.0] - 2026-10-12

First Marketplace release, published as a pre-release.

### Added

- **Entity diagrams.** `DB2: New Diagram` creates a `.db2diagram` file that opens in a diagram editor: add tables from a searchable tree, see real foreign key relationships drawn with crow's-foot cardinality, filter the canvas, navigate with an overview map, and re-run automatic layout. Diagrams support undo/redo and hot exit through VS Code's own custom editor plumbing.
- **Diagram sync and repair.** Sync a diagram against the live catalog to pick up added, changed or dropped tables, with a summary of what changed and a prompt before anything is removed. Tables a relationship points at but the diagram is missing can be added in one step, several at a time.
- **Diagram export.** Export to `.drawio` (lossless — the same serializer that saves the file), DBML, or Frictionless Table Schema.
- **Schema import and export.** Export catalog metadata to DBML or Frictionless Table Schema, and import supplemental metadata from either format for environments where the DB2 catalog is incomplete.
- **SQL schema imports.** Import metadata from site-specific tables by supplying up to three statements — tables, columns and relationships — and mapping each statement's result columns onto the fields the extension understands. Saved imports live in `db2-workbench.sqlImports`, are attached to the connections that use them, and can be edited and refreshed in place.
- **Import visibility.** Imported tables and columns are badged in the schema tree and on diagrams so imported metadata is never mistaken for the real catalog. A View Imports dialog lists everything imported for a connection and can disable an import without deleting it.
- **Table Data tab.** Browse and search a table's data from the schema browser, with add, edit and delete row support and a panel that shows the generated SQL as it runs, statement by statement.
- **Advised Indexes tab.** DB2's own index advice from `QSYS2.SYSIXADV`, with generated `CREATE INDEX` DDL that can be run from the tab and a refresh that rechecks the live advice.
- **Columns, Table Keys, Foreign Keys and Indexes tabs** in the schema browser, backed by `QSYS2.SYSCOLUMNS2`, `SYSCST`, `SYSKEYCST`, `SYSREFCST` and the index catalog.
- Refresh and Export actions on every data table in the extension's webviews.

### Changed

- Catalog metadata is cached per **connection** rather than per editor session, so two SQL tabs, the schema browser and a diagram pointed at the same connection share one set of lookups instead of each re-querying.
- Per-table catalog lookups are batched: loading a diagram or a multi-table statement issues one chunked query instead of one query per table.
- The schema tree is virtualized and filter-driven, so large schemas stay responsive.
- The schema tree is now a single shared component used by both the schema browser (single-select) and the diagram table picker (multi-select).

### Fixed

- Reconnect handling after a dropped connection.
- Column name handling where a table's short (system) name and long (SQL) name differ.

## Earlier beta builds

- SQL and stored procedure execution over ODBC, with a paged results grid, per-file sessions, query and connection history, and results openable in an editor tab or separate window.
- Connection management with passwords held in VS Code secret storage.
- SQL autocomplete for schemas, tables and columns, and `F12` to open a table's definition.
- SQL formatting, including embedded host-language SQL, with configurable indentation, keyword case, wrapping and clause layout.
