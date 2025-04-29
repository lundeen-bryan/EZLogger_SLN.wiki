# User Controls & Forms

This page explains how EZLogger uses WPF UserControls inside WinForms forms, including techniques for adding button functionality, exposing properties for reuse, and wiring keyboard shortcuts for accessibility.

<!-- TOC -->

- [Adding Button Functionality in a WPF UserControl Hosted in WinForms](#adding-button-functionality-in-a-wpf-usercontrol-hosted-in-winforms)
	- [Hosting and Wiring Example](#hosting-and-wiring-example)
- [Adding Keyboard Shortcuts to WPF Buttons](#adding-keyboard-shortcuts-to-wpf-buttons)
	- [Required Setup](#required-setup)
	- [Example](#example)
- [Exposing Properties in Custom WPF Controls](#exposing-properties-in-custom-wpf-controls)
	- [Example: Exposing Button and CheckBox Content](#example-exposing-button-and-checkbox-content)
- [Best Practices for UserControls and Forms](#best-practices-for-usercontrols-and-forms)

<!-- /TOC -->

---

## Adding Button Functionality in a WPF UserControl Hosted in WinForms

In EZLogger, WPF UserControls are hosted inside WinForms forms using `ElementHost`. Buttons inside these WPF controls can easily trigger actions either through standard click events or via shortcuts.

### Hosting and Wiring Example

1. **Create a WinForm Host**
```vbnet
Imports System.Windows.Forms
Imports System.Windows.Forms.Integration

Public Class ApprovedByHost
    Inherits Form
    Private elementHost As ElementHost
    Private wpfForm As YourWpfForm

    Public Sub New()
        InitializeComponent()
    End Sub

    Private Sub InitializeComponent()
        Me.elementHost = New ElementHost()
        Me.wpfForm = New YourWpfForm()
        Me.elementHost.Dock = DockStyle.Fill
        Me.elementHost.Child = Me.wpfForm
        Me.Controls.Add(Me.elementHost)
        Me.StartPosition = FormStartPosition.CenterScreen
    End Sub
End Class
```

2. **Add a Button in the WPF Form XAML**
```xml
<Button x:Name="btnApprove" Content="Approve" Width="100" Height="30" Click="btnApprove_Click" />
```

3. **Handle the Button Click in Code-Behind**
```vbnet
Private Sub btnApprove_Click(sender As Object, e As RoutedEventArgs)
    MessageBox.Show("Approved!")
End Sub
```

This structure allows for a clean separation of concerns: WinForms manages the hosting, WPF manages the visual UI, and button clicks are handled inside the WPF control's own code.

---

## Adding Keyboard Shortcuts to WPF Buttons

To support keyboard shortcuts (e.g., Alt+S) even when hosted inside a WinForms form, EZLogger uses a combination of WPF event simulation and a ShortcutHandler.

### Required Setup
- Host form (`Form`) must set `KeyPreview = True`.
- Shortcuts registered in form's load event.
- Buttons are triggered by simulating `Click` events programmatically.

### Example

1. **Register a Shortcut in Host Form**
```vbnet
Imports EZLogger.Helpers

Private Sub UpdateInfoHost_Load(sender As Object, e As EventArgs) Handles MyBase.Load
    Me.KeyPreview = True
    _shortcutHandler = New ShortcutHandler(Me)

    _shortcutHandler.RegisterShortcut(Keys.S, Keys.Alt, Sub()
        Dim view = TryCast(ElementHost1.Child, UpdateInfoView)
        If view IsNot Nothing Then
            view.BtnSave.RaiseEvent(New RoutedEventArgs(System.Windows.Controls.Button.ClickEvent))
        End If
    End Sub)
End Sub
```

2. **Reusable Helper for Button Clicks**
```vbnet
Public Sub TriggerButtonClick(button As System.Windows.Controls.Button)
    button.RaiseEvent(New RoutedEventArgs(System.Windows.Controls.Button.ClickEvent))
End Sub
```

This ensures that keyboard shortcuts work reliably, even when Word or the Ribbon UI might otherwise steal focus.

---

## Exposing Properties in Custom WPF Controls

EZLogger uses **dependency properties** to make WPF UserControl properties easily configurable externally.

### Example: Exposing Button and CheckBox Content

1. **UserControl XAML**
```xml
<Button Content="{Binding ButtonContent, RelativeSource={RelativeSource AncestorType=UserControl}}" />
<CheckBox Content="{Binding CheckBoxContent, RelativeSource={RelativeSource AncestorType=UserControl}}" />
```

2. **UserControl Code-Behind**
```vbnet
Public Shared ReadOnly ButtonContentProperty As DependencyProperty =
    DependencyProperty.Register("ButtonContent", GetType(String), GetType(TaskStepControl), New PropertyMetadata("Button"))

Public Property ButtonContent As String
    Get
        Return CType(GetValue(ButtonContentProperty), String)
    End Get
    Set(value As String)
        SetValue(ButtonContentProperty, value)
    End Set
End Property

Public Shared ReadOnly CheckBoxContentProperty As DependencyProperty =
    DependencyProperty.Register("CheckBoxContent", GetType(String), GetType(TaskStepControl), New PropertyMetadata("CheckBox"))

Public Property CheckBoxContent As String
    Get
        Return CType(GetValue(CheckBoxContentProperty), String)
    End Get
    Set(value As String)
        SetValue(CheckBoxContentProperty, value)
    End Set
End Property
```

3. **Using the Custom Control in a Parent Form**
```xml
<local:TaskStepControl ButtonContent="Run" CheckBoxContent="Enable Logging" />
```

This pattern allows dynamic setting of Button and CheckBox text without needing to touch the UserControl's internals.

---

## Best Practices for UserControls and Forms

- **Use ElementHost properly:** Always fully dock the WPF control inside the WinForms host.
- **Set KeyPreview to True:** Essential for intercepting shortcut keys.
- **Simulate Button Clicks:** Programmatically trigger click events for shortcuts.
- **Use Dependency Properties:** When exposing values outside of UserControls.
- **Separate Hosting and Logic:** Host form handles hosting; WPF view handles UI and events.

---

# Related Pages

- [Configuration Management](Configuration-Management)
- [Architecture Overview](Architecture-Overview)

---

Last Updated: April 28, 2025
