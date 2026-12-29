<h1 align="center">DTSX Inspector</h1>

<p align="center">
  Inspect Microsoft SQL Server Integration Services packages in your browser.
</p>

<p align="center">
  <a href="./docs/images/control-flow.png"><img src="./docs/images/control-flow.png" width="380" alt="Control flow diagram in Dark mode"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="./docs/images/control-flow-light.png"><img src="./docs/images/control-flow-light.png" width="380" alt="The same control flow diagram in Light mode"></a>
</p>

<p align="center"><em>The same warehouse control flow in Dark and Light themes. Select either image to view it full size.</em></p>

## Quick start

1. Download [`index.html`](./index.html) and open it locally in Chrome or Edge. The inspector runs offline from this single file.
2. Choose **Load file** or drag a package onto the XML input. The inspector parses `.dtsx`, `.xml`, and `.txt` files that contain SSIS XML.
3. To inspect pasted XML, choose **Parse** or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (<kbd>Cmd</kbd> + <kbd>Enter</kbd> on macOS).
4. Open **Design** to explore control flow or **Details** to inspect values, bindings, and code. Use **System**, **Light**, or **Dark** to switch themes.

## Save and use project folders

1. Open the arrow beside **Load file** and choose **Add folder**. Select a project folder and grant read access when prompted. You can save up to 20 folders.
2. Select **Load file** to choose a package from the most recently added folder. To open a different folder once, select it from the dropdown. To make it the default, add it again.
3. Select **×** to forget a folder. The menu stays open and the next most recently added folder becomes the default. The reset icon removes all saved folders. **Clear** resets the package and keeps your saved folders.

The menu shows each folder’s name and any parent path the browser can resolve from other saved folders. Hover over a location to see the full available path. Chrome and Edge do not expose the absolute Windows path.

If the browser blocks access to Documents or Downloads, choose a project subfolder inside it. If a saved location is unavailable, select **Load file** again to use the standard file picker. The browser chooses its starting folder.

## Design

- Search for a task by name, or select it on the diagram. The sidebar links to its parameter and variable usage, its configuration or code, and its **Previous** and **Next** connections.
- Browse containers and event handlers. The diagram uses positions and connector paths saved by the SSIS designer when available.
- Drag to pan, use <kbd>Shift</kbd> + scroll to pan sideways, or use <kbd>Alt</kbd> + scroll to zoom. Select **Fit** to see the whole diagram or **Expand diagram** to fill the browser tab. Press <kbd>Esc</kbd> to return.

### Edit the diagram

1. Select the pencil beside **Fit**. Drag an existing Script or Execute SQL task to move it, or drag its right edge to resize it. Shift-click tasks to add or remove them from the selection. Drag any selected task to move the group together. With a task focused, use the arrow keys to move it or <kbd>Shift</kbd> + <kbd>←</kbd> / <kbd>→</kbd> to resize.
2. The grid follows pan and zoom. Alignment guides take priority over grid snapping near matching edges, centers, widths or equal gaps. Select a parent with two branches or Shift-click both children, then choose **Align** to place them on one row at equal center distances from the parent. The parent moves right if the left branch needs space. For a single task without a split, Align centers it on its connected tasks. For a selection containing several branch pairs, Align balances each pair. Task heights stay fixed.
3. Select **Done**, then **Review** to confirm the layout changes before saving. **Reset** restores the last loaded or saved layout and keeps pending value edits.

The editor reroutes connected arrows and preserves execution rules. Saving requires supported designer layout entries for the changed tasks and their connectors. If the review reports a preview-only layout, reset the design to save other edits.

## Details

- **Compact** is the default. It shows parameters in a table with full, wrapping values and collapses the Variables section. **Standard** shows parameter cards in a wider column beside scoped variables.
- Filter parameters, variables, bindings, task configuration, and source. A search like `@ST_Validate_Order_Payload` shows the selected task’s references and their read/write indicators.
- Use **Config** to review task settings and declared bindings. Use **Code** to view or copy embedded Script Task source and inline SQL. C# and T-SQL have syntax highlighting and line numbers.

<p align="center">
  <a href="./docs/images/task-details-dark-preview.png"><img src="./docs/images/task-details-dark-preview.png" width="380" alt="Dark-mode Details view with filtered parameters and syntax-highlighted C# source"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="./docs/images/task-details-light-preview.png"><img src="./docs/images/task-details-light-preview.png" width="380" alt="Light-mode Details view with the same filtered parameters and C# source"></a>
</p>

<p align="center"><em>Task-filtered parameters and embedded C# source in Dark and Light themes.</em></p>

## Check the package

- Select the **Problems** icon in Details to see findings across the package. Select a finding to open the relevant task. The diagram marks errors in red and warnings in amber. Findings identify disabled tasks.
- Select a task’s **Errors** or **Warnings** badge to see its findings. When the source opens, affected line numbers appear in red for errors and amber for warnings. Hover over the **!** for the message. Select a finding to jump to its source line or open **Config** for a setting with no source line.
- If a script writes to a variable declared in `ReadOnlyVariables`, move it to `ReadWriteVariables` in the task configuration. For a missing read binding, check that the name and capitalization match the declaration.

The checker reads the package locally. It checks direct script references against the declared read and write lists. The checker reports errors and warnings. It skips unresolved system and project references, missing source and runtime connection details when the package lacks enough information to verify them. It does not run the package or connect to a database.

For Execute SQL tasks, **Config** shows the connection, SQL source and result type. The connection includes the manager name, server and database when available. Export JSON includes provider details, expression references and parameter and result mappings. The connection summary omits passwords and full connection strings.

## Edit and review changes

1. In **Details → More options**, choose **Edit parameters and variables**. Check the scope before editing a variable with a shared name. Select **Done editing** to return to the read-only view with your changes still pending.
2. Select **Save DTSX** or **Download DTSX** in More options, or press <kbd>Ctrl</kbd> + <kbd>S</kbd> (<kbd>Cmd</kbd> + <kbd>S</kbd> on macOS) to open the review dialog. It shows the original and proposed values for changed parameters and variables. Layout changes use a confirmation without coordinates. Sensitive parameter values are masked in the review dialog.
3. Confirm in the dialog to write the package or return to editing. **Undo all** in More options discards pending changes. If the original changed on disk, the inspector downloads a separate copy.

Editing supports string, numeric and Boolean values in complete, unsigned, unencrypted UTF-8 packages. The editor leaves read-only, expression-driven, system and sensitive variables untouched. It patches the original XML at the selected values and verifies the result before writing. Save pending changes in Visual Studio first and validate the edited package in your target SSIS environment.

## Export and privacy

- Review the JSON before sharing it. It can contain sensitive values and embedded source code.
- **Export JSON** includes all extracted parameters, variables, tasks, checker findings, usage, and control flow data, including layout, even while a filter is active.
- The **Copy prompt** icon reveals optional fields below the toolbar and is highlighted after JSON export. Add a use case, an error, or leave both blank for a general review. Paste the prompt and attach the JSON separately.
- For enabled-flow analysis, filter tasks and control flow nodes to `enabled: true`. The `disabled` flag records the item's own setting, while `disabledByAncestor` identifies tasks under a disabled container or event handler. A constraint with `connectsEnabledTasks: true` links two enabled tasks. These flags describe package configuration. Precedence outcomes and expressions still determine what runs.
- Package processing and export happen in the browser. The inspector makes no network requests and uses no uploads, analytics, cookies, or external dependencies.
- The theme preference is saved locally. Package contents and individual file handles stay in memory for the current session. The inspector stores optional read-only folder handles in IndexedDB in the order you added them. If storage is unavailable, locations last for the current session.

## Supported inputs

- The inspector accepts files up to 15 MB, rejects DTD and entity declarations, and limits XML depth and element count.
- Script Tasks can display plain-text source stored in the package, with priority given to `ScriptMain.cs`, `ScriptMain.vb`, and `ScriptMain.fs`. Compiled-only VSTA projects have no plain-text source to display.
- For Execute SQL Tasks that use a variable or file as their SQL source, **Config** shows the source reference.
