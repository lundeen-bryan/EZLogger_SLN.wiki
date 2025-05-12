<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Understanding Microsoft.Office.Interop.Word.Document vs Microsoft.Office.Tools.Word.Document in EZLogger</h1>
<h2>Date: 2025-05-10</h2>
<h3>Overview</h3>
<p>While building EZLogger, a VSTO-based Word Add-in, I encountered persistent runtime errors when interacting with document-level properties and task pane controls. These errors were due to confusion between two similarly named but distinct types:</p>
<ul>
<li>
<p><code inline="">Microsoft.Office.Interop.Word.Document</code> (basic COM interop)</p>
</li>
<li>
<p><code inline="">Microsoft.Office.Tools.Word.Document</code> (VSTO-enhanced host item)</p>
</li>
</ul>
<p>This article documents the specific error I encountered, how I diagnosed the root cause, and the final solution I adopted in my application.</p>
<hr>
<h3>The Problem</h3>
<p>The error that kept appearing was this:</p>
<pre><code>System.InvalidCastException  
HResult=0x80004002  
Message=Unable to cast COM object of type 'Microsoft.Office.Interop.Word.DocumentClass' to interface type 'Microsoft.Office.Tools.Word.Document'.  
This operation failed because the QueryInterface call on the COM component for the interface with IID '{BF1B29C2-9873-41B7-9B45-F22C50432BB1}' failed  
due to the following error: No such interface supported (Exception from HRESULT: 0x80004002 (E_NOINTERFACE)).
</code></pre>
<p>This occurred in multiple locations, particularly when I attempted to access controls or task pane logic linked to the active Word document.</p>
<h3>Root Cause</h3>
<p>I was using <code inline="">Globals.ThisAddIn.Application.ActiveDocument</code> and passing it around as a <code inline="">Microsoft.Office.Interop.Word.Document</code>. That works fine for basic operations like reading/writing document properties, but it fails when a <code inline="">Microsoft.Office.Tools.Word.Document</code> is expected — such as when accessing task pane controls or host items.</p>
<p>Casting directly from <code inline="">Interop.Word.Document</code> to <code inline="">Tools.Word.Document</code> causes the COM exception above because they are fundamentally different COM interfaces.</p>
<hr>
<h3>When to Use Each Type</h3>

Scenario | Use Interop.Word.Document | Use Tools.Word.Document
-- | -- | --
Reading or writing custom document properties | ✅ Yes | ❌ No
Working with VSTO task panes or host controls | ❌ No | ✅ Yes
Accessing Word content or saving files | ✅ Yes | ✅ Yes (inherits interop)
Calling Globals.Factory.GetVstoObject(...) | ❌ No | ✅ Required


<hr>
<h3>My Solution: Use Both Side-by-Side</h3>
<p>Instead of replacing all document usage with <code inline="">Tools.Word.Document</code>, I opted for a clean and simple split at the call site. Here’s what I did:</p>
<pre><code class="language-vbnet">Dim wordDoc As Word.Document = DocumentHelper.GetActiveWordDocument()
Dim vstoDoc As Microsoft.Office.Tools.Word.Document = Globals.Factory.GetVstoObject(wordDoc)
</code></pre>
<p>Then, I used:</p>
<ul>
<li>
<p><code inline="">wordDoc</code> for writing and reading document properties with <code inline="">DocumentPropertyHelper</code></p>
</li>
<li>
<p><code inline="">vstoDoc</code> for task-pane or control logic that requires the enhanced VSTO object</p>
</li>
</ul>
<p>This allowed me to avoid rewriting large parts of my codebase and ensured that casting was done safely in a single location.</p>
<hr>
<h3>Summary</h3>
<p>This issue taught me that VSTO solutions require clear separation between standard COM interop documents and VSTO host documents. The former is fine for most tasks, but anything involving task panes, content controls, or designer elements requires the VSTO object.</p>
<p>By explicitly declaring both document types at the call site and assigning them accordingly, I resolved the casting exception without invasive refactoring.</p>
<p>This small but important distinction helped eliminate runtime errors and clarified my architecture across all handlers and views in EZLogger.</p>
<hr>
<h3>Additional Tip</h3>
<p>Avoid passing a <code inline="">Word.Document</code> around when you're unsure what will be needed. Create both references (<code inline="">wordDoc</code> and <code inline="">vstoDoc</code>) at the start of any complex handler and use them intentionally.</p></body></html><!--EndFragment-->
</body>
</html>

### SEE ALSO:

- https://learn.microsoft.com/en-us/dotnet/api/microsoft.office.tools.word.document?view=vsto-2022
- https://learn.microsoft.com/en-us/visualstudio/vsto/word-object-model-overview?view=vs-2022&tabs=csharp