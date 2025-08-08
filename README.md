
# MATLAB Tips & Tricks – Auto-Open Previous Editor Files

This snippet reads MATLAB’s `MATLABDesktop.xml.prev` configuration file to find the files that were open in the previous session, and then reopens them automatically in the MATLAB editor.  
Useful if MATLAB didn’t restore your workspace, or if you want to grab your last set of working files quickly.

---

## 💡 How It Works
1. **Read MATLAB Desktop Config**
   - The `xmlread` function loads the `MATLABDesktop.xml.prev` file from your MATLAB preferences folder.

2. **Extract "Client" Elements**
   - Finds all `<Client>` XML nodes (these represent open documents, workspace, etc.).

3. **Filter Only Real Files**
   - Checks if the title attribute corresponds to an actual file path.
   - Ignores the workspace or other non-file entries.

4. **Open Files**
   - Reopens them in the MATLAB Editor.

---

## 📜 Code

```matlab
% Parse MATLAB's previous session XML file
xmlFiles = xmlread([prefdir filesep 'MATLABDesktop.xml.prev']);

% Retrieve the <Client> elements
FileNodes = xmlFiles.getElementsByTagName('Client');

% Get number of elements
nrFiles = FileNodes.getLength;

% Preallocate
Files  = cell(nrFiles, 1);
isFile = zeros(nrFiles, 1);

% Loop over all nodes (Java indexing starts at 0)
for iNode = 0:nrFiles-1
    % Get the file name from the "Title" attribute
    Files{iNode+1} = char(FileNodes.item(iNode).getAttribute('Title'));
    
    % Check if it's a real file (not Workspace)
    isFile(iNode+1) = exist(Files{iNode+1}, 'file') == 2 ...
                      && ~strcmp(Files{iNode+1}, 'Workspace');
end

% Keep only valid files
MyFiles = Files(find(isFile));

% Open them in the MATLAB editor
edit(MyFiles{:});
````

---

## 🛠 Tips & Tricks

* **🔍 Find MATLAB’s Pref Folder**
  Use:

  ```matlab
  prefdir
  ```

  This returns the path to MATLAB’s preference directory.

* **📂 Restore Even Older Sessions**
  Look for:

  ```
  MATLABDesktop.xml
  MATLABDesktop.xml.prev
  ```

  in the prefdir — sometimes `.prev` contains the last *good* session.

* **🚀 Speed Up Startup**
  Place this script in your `startup.m` file to auto-open the last session’s files when MATLAB launches.

* **⚠️ Safety Tip**
  Avoid auto-editing this XML file directly — MATLAB might overwrite it while running.

---

## 📌 Example Usage

To open your last session files at startup:

```matlab
% In startup.m
restore_last_session
```

```

---


```
