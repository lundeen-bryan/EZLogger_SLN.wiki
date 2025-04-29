# Architecture Overview

This page covers several important architectural patterns used in EZLogger, focusing on clean separation between logic and UI, cross-view communication, and how WPF UserControls are hosted inside WinForms forms in the VSTO environment.

<!-- TOC -->

- [Using DTOs (Data Transfer Objects)](#using-dtos-data-transfer-objects)
	- [Example: AboutInfoResult DTO](#example-aboutinforesult-dto)
- [Passing Data Between Views](#passing-data-between-views)
	- [Example: Passing selected property values](#example-passing-selected-property-values)
	- [Typical workflow:](#typical-workflow)
- [Hosting a WPF UserControl in a Modal Windows Form](#hosting-a-wpf-usercontrol-in-a-modal-windows-form)
	- [Key components:](#key-components)
	- [Hosting Example](#hosting-example)
	- [Launching the Modal Form](#launching-the-modal-form)
- [Execution Flow](#execution-flow)
- [Best Practices Summary](#best-practices-summary)

<!-- /TOC -->
---

## Using DTOs (Data Transfer Objects)

A **DTO** is a lightweight class that **carries structured data between parts of the application** without containing any behavior or logic.

In EZLogger, DTOs are used to:
- Pass data from backend logic handlers to WPF views.
- Reduce clutter and logic inside view code-behinds.
- Provide consistent error handling using `HasError` flags.
- Keep handlers and UI layers cleanly separated.

### Example: AboutInfoResult DTO

```vbnet
Public Class AboutInfoResult
    Public Property CreatedBy As String
    Public Property SupportEmail As String
    Public Property LastUpdate As String
    Public Property VersionNumber As String
    Public Property LatestChange As String
    Public Property ErrorMessage As String

    Public ReadOnly Property HasError As Boolean
        Get
            Return Not String.IsNullOrEmpty(ErrorMessage)
        End Get
    End Property
End Class
```

Usage in a view:

```vbnet
Dim result = _handler.LoadAboutInfo(ConfigHelper.GetGlobalConfigPath())
If result.HasError Then
    MessageBox.Show(result.ErrorMessage)
Else
    TxtVersion.Text = result.VersionNumber
    TxtCreatedBy.Text = result.CreatedBy
    ' etc.
End If
```

**When to use DTOs:**
- Returning multiple related values from a handler.
- Separating data processing from UI logic.
- Simplifying error checking across view layers.

---

## Passing Data Between Views

In EZLogger, each WPF view is hosted inside its own WinForms `ElementHost`. This makes direct MVVM-style binding between views impractical. Instead, simple **temporary properties** are used to pass values.

### Example: Passing selected property values

```vbnet
Public Property InitialPropertyName As String = ""
Public Property InitialPropertyValue As String = ""
```

### Typical workflow:
1. In `PatientInfoHandler`, capture the selected property name and value.
2. Create a new instance of `UpdateInfoHost`.
3. Assign the captured values to the new view (`UpdateInfoView`).
4. The receiving view reads the values during its `Loaded` event.

This approach avoids:
- Static shared state.
- Complex event aggregation.
- Cross-thread UI access issues.

It favors **simplicity** and **reliability** in the WinForms-hosted WPF model used by EZLogger.

---

## Hosting a WPF UserControl in a Modal Windows Form

EZLogger often hosts modern WPF-based UI inside WinForms forms to allow compatibility with Word VSTO Add-ins.

### Key components:

| Type | Name | Purpose |
|:-----|:-----|:--------|
| WPF Control | `UserControl1.xaml` | The WPF UserControl to display |
| Windows Form | `Form1.vb` | Hosts the WPF control using an `ElementHost` |
| Ribbon Button | `AboutButton` | Triggers showing the form |
| Integration | `ElementHost` | Bridges WPF and WinForms layers |

### Hosting Example

```vbnet
Imports System.Windows.Forms.Integration

Public Class Form1
    Private Sub Form1_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        Dim myControl As New UserControl1()
        ElementHost1.Dock = DockStyle.Fill
        ElementHost1.Child = myControl
    End Sub
End Class
```

### Launching the Modal Form

```vbnet
Private Sub AboutButton_Click(sender As Object, e As RibbonControlEventArgs) Handles AboutButton.Click
    Dim aboutForm As New Form1()
    aboutForm.StartPosition = FormStartPosition.CenterScreen
    aboutForm.ShowDialog() ' Use Show() for blocking, Show() for non-blocking
End Sub
```

---

## Execution Flow

```plaintext
[Ribbon Button Clicked]
      ↓
[Form1 Opens]
      ↓
[ElementHost Loads WPF UserControl]
      ↓
[Modal Window Displays Modern WPF UI]
```

---

## Best Practices Summary

- **Use DTOs** to decouple handlers and views.
- **Pass values directly** between views using simple public properties for fast and safe communication.
- **Host WPF in WinForms** to modernize UI while staying compatible with Word and VSTO constraints.
- **Use ElementHost carefully**: always ensure controls are fully docked and sized properly.

---

# Related Pages
