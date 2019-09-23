## Creating a custom modifier to alter data

Modifiers are used to alter the resulting data either gathered by the document or entered by the user. This can be useful for removing unwanted characters, appending required strings, or any other alterations required. Many common modifiers are included within the product by default. However, if necessary, custom ones may be created.

To create a custom modifier, the **BasePropertyModifier** class must be inherited. The required properties and methods must then be populated for the desired result.


***

**Sample inherited **BasePropertyModifier** used to create a **FaxNumberFilter** modifier:**

This sample modifier removes any character that is not numeric, '-', '+', or '.'. As this filter has nothing to configure, the **CanConfigure** property returns false, and the **Configure** method contains no logic.

```
using XpsDriverWizard;
using XpsDriverWizard.Wizard;
using XpsDriverWizard.Wizard.Workflows_v1.Modifiers;
using XpsDriverWizard.Wizard.Workflows_v1.Properties;

[Serializable]
public class FaxNumberFilter : BasePropertyModifier
{
    public override bool CanConfigure { get { return false; } }

    public override string Description { get { return "Fax Number Filter"; } }

    public override string DetailedDescription { get { return "Fax Number Filter"; } }

    private static List<char> _PermittedText = new List<char> { '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '-', '+', '.' };

    public FaxNumberFilter()
    {
        this.IsConfigured = true;
    }

    public override string ApplyModifier(string data)
    {
        string filteredData = "";
        foreach (char c in data)
        {
            if (_PermittedText.Contains(c))
            {
                filteredData += c;
            }
        }
        return filteredData.Trim();
    }

    public override BasePropertyModifier Clone()
    {
        FaxNumberFilter newModifier = new FaxNumberFilter();
        newModifier.IsConfigured = this.IsConfigured;
        return newModifier;
    }

    public override bool Configure(Window parent, string sampleInput)
    {
        //Nothing to Configure
        return true;
    }
}
```

***

**Sample inherited **BasePropertyModifier** used to create a **AppendRightStringModifier** modifier:**

This sample modifier appends a text to the right of the original value. The text to be appended is determined during the workflow configuration. As this filter requires configuration, the **CanConfigure** property returns true, and the **Configure** method prompts for the required input.

```
using XpsDriverWizard;
using XpsDriverWizard.Wizard;
using XpsDriverWizard.Wizard.Workflows_v1.Modifiers;
using XpsDriverWizard.Wizard.Workflows_v1.Properties;

[Serializable]
public class AppendRightStringModifier : BasePropertyModifier
{
    public string AppendString { get; set; } = "";
    public override string DetailedDescription
    {
        get
        {
            return "Append '" + AppendString + "' to the Right";
        }
    }
    public override string Description
    {
        get
        {
            return "Append text to right of string";
        }
    }
    public override BasePropertyModifier Clone()
    {
        AppendRightStringModifier tmp = new AppendRightStringModifier();
        tmp.AppendString = this.AppendString;
        tmp.IsConfigured = this.IsConfigured;
        return tmp;
    }
    public AppendRightStringModifier() : base()
    {

    }
    public AppendRightStringModifier(string appendString) : base()
    {
        AppendString = appendString;
    }
    public override bool CanConfigure
    {
        get
        {
            return true;
        }
    }
    public override bool Configure(System.Windows.Window parent, string sampleInput)
    {
        TextInputDialogWpf tid = new TextInputDialogWpf(parent);
        tid.Title = "Append text to right of string";
        tid.Message = "Please enter the text that you would like to append to the right of the value: " + "\r\n" + sampleInput;
        tid.Value = AppendString;

        if (tid.ShowDialog().Value)
        {
            AppendString = tid.Value;

            IsConfigured = true;
            return true;
        }

        return false;
    }
    public override string ApplyModifier(string data)
    {
        if (data != null)
        {
            return data + AppendString;
        }
        return data;
    }
}
```
