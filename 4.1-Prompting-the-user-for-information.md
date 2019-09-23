## Prompting the user for information

User Prompts are used to customize how the user inputs data while printing. This can be useful for requesting data from a back-end system or creating custom controls. Many common prompts are included within the product by default. However, if necessary, custom ones may be created.

To create a custom User Prompt, the **UserPromptBase** class must be inherited. The required properties and methods must then be populated for the desired result. The **GetControl** method creates the UI that the user will interact with, while the **CalculateResult** method will determine the final result that is used to submit the document. The public properties will automatically appear in the properties section of the configuration dialog.

***

**Sample inherited **UserPromptBase** used to create a **UserPromptStaticTextField** modifier:**

This sample User Prompt allows the user to enter a single line of text. For this prompt to be used within the UPD printer, the workflow must be designed to use it through code or configuration. When the user submits a document through the configured workflow, the User Prompt will then be displayed along with any other configured User Prompt controls.


```
using XpsDriverWizard.Wizard.Workflows_v1;

[Serializable]
public class UserPromptStaticTextField : UserPromptBase
{
    public UserPromptStaticTextField()
    {
    }

    public UserPromptStaticTextField(string name, string visible)
    {
        Name = name;
        Visible = visible;
    }

    public override string PromptTypeDescription { get { return "Single Line Text"; } }

    [DisplayName("Max Length")]
    public int MaxLength { get; set; } = int.MaxValue;

    [DisplayName("Min Length")]
    public int MinLength { get; set; } = 0;

    public override UserPromptBase Clone()
    {
        UserPromptStaticTextField newProperty = new UserPromptStaticTextField();
        CopyTo(newProperty);
        return newProperty;
    }

    public override bool Configure()
    {
        return true;
    }

    public override void CopyTo(UserPromptBase targetProperty)
    {
        if (typeof(UserPromptStaticTextField).IsAssignableFrom(targetProperty.GetType()))
        {
            CopyTo((UserPromptStaticTextField)targetProperty);
        }
    }

    public void CopyTo(UserPromptStaticTextField targetProperty)
    {
        base.CopyTo(targetProperty);

        targetProperty.MaxLength = this.MaxLength;
        targetProperty.MinLength = this.MinLength;
    }

    private TextBox _TxtControl = null;
    public override System.Windows.UIElement GetControl(out ValidateResult validator, string defaultValue)
    {
        validator = new ValidateResult((out string errorMessage) => {
            errorMessage = null;
            return true;
        });

        _TxtControl = new TextBox() { Margin = new System.Windows.Thickness(10), MinWidth = 100, VerticalAlignment = System.Windows.VerticalAlignment.Center, MaxLength = this.MaxLength };
        _TxtControl.Text = defaultValue;

        return _TxtControl;
    }

    public override bool Validate()
    {
        string resultValue = _TxtControl?.Text;
        if (resultValue.Length >= MinLength && resultValue.Length <= MaxLength)
        {
            return true;
        }
        return false;
    }

    public override void CalculateResult()
    {
        UiResult = _TxtControl?.Text;
    }

    public override void Reset()
    {
        //
    }
}
```
