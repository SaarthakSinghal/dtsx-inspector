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

1. Download [`index.html`](./index.html) and open it locally in Chrome or Edge. A single HTML file contains the inspector.
2. Choose **Load file** or drag a package onto the XML input. The inspector parses `.dtsx`, `.xml`, and `.txt` files that contain SSIS XML.
3. To inspect pasted XML, choose **Parse** or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (<kbd>Cmd</kbd> + <kbd>Enter</kbd> on macOS).
4. Open **Design** to explore control flow or **Details** to inspect values, bindings, and code. Use **System**, **Light**, or **Dark** to switch themes.

## Design

- Search for a task by name, or select it on the diagram. The sidebar links to its parameter and variable usage, its configuration or code, and its **Previous** and **Next** connections.
- Browse containers and event handlers. The diagram uses positions and connector paths saved by the SSIS designer when available.
- Drag to pan, use <kbd>Shift</kbd> + scroll to pan sideways, or use <kbd>Alt</kbd> + scroll to zoom. Select **Fit** to see the whole diagram or **Expand diagram** to fill the browser tab. Press <kbd>Esc</kbd> to return.

## Details

- **Compact** is the default. It shows parameters in a table with full, wrapping values and collapses the Variables section. **Standard** shows parameter cards in a wider column beside scoped variables.
- Filter parameters, variables, bindings, task configuration, and source. A search like `@ST_Validate_Order_Payload` shows the selected tasks references and their read/write indicators.
- Use **Config** to review task settings and declared bindings. Use **Code** to view or copy embedded Script Task source and inline SQL. C# and T-SQL have syntax highlighting and line numbers.

<p align="center">
  <a href="./docs/images/task-details-dark.png"><img src="./docs/images/task-details-dark-preview.png" width="380" alt="Dark-mode Details view with filtered parameters and syntax-highlighted C# source"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="./docs/images/task-details.png"><img src="./docs/images/task-details-light-preview.png" width="380" alt="Light-mode Details view with the same filtered parameters and C# source"></a>
</p>

<p align="center"><em>Task-filtered parameters and embedded C# source in Dark and Light themes.</em></p>

## Edit package parameters

1. In **Details**, open **More options**, select **Edit parameters**, and change the values you need.
2. Open **More options** again and select **Done editing** to return to the read-only view.
3. From **More options**, select **Save DTSX** if the browser allows direct file access. Otherwise, select **Download DTSX** for an edited copy. If the inspector detects a change to the original on disk, it downloads a separate copy.

Save any pending changes in Visual Studio before editing the same package externally. Visual Studio may prompt you to reload the file.

## Export and privacy

- **Export JSON** includes all extracted parameters, variables, tasks, usage, and control flow data, including layout, even while a filter is active.
- The **Copy prompt** icon reveals optional fields below the toolbar and is highlighted after JSON export. Add a use case, an error, or leave both blank for a general review. Paste the prompt and attach the JSON separately.
- For enabled-flow analysis, filter tasks and control flow nodes to `enabled: true`. The `disabled` flag records the item's own setting, while `disabledByAncestor` identifies tasks under a disabled container or event handler. A constraint with `connectsEnabledTasks: true` links two enabled tasks. These flags describe package configuration. Precedence outcomes and expressions still determine what runs.
- Package processing and export happen in the browser. The inspector makes no network requests and uses no uploads, analytics, cookies, or external dependencies.
- The theme preference is saved locally. Package contents and file handles are kept in memory for the current session. The browser may remember the last folder used by its file picker.

## Supported inputs

- The inspector accepts files up to 15 MB, rejects DTD and entity declarations, and limits XML depth and element count.
- Script Tasks can display plain-text source stored in the package, with priority given to `ScriptMain.cs`, `ScriptMain.vb`, and `ScriptMain.fs`. Compiled-only VSTA projects have no plain-text source to display.
- For Execute SQL Tasks that use a variable or file as their SQL source, **Config** shows the source reference.
