# FabSoft Universal Printer Driver API Overview

The FabSoft Universal Printer Driver (UPD) allows plugins to control how documents are delivered. In addition to providing the ability to intelligently route the document, methods are available to prompt the user for details, retrieve data from back-end systems, and update statuses repeatedly. Combining these features provide a user-friendly experience that is capable of simplifying complex tasks with great accuracy.

Product documentation (not including the API) is available at: [FabSoft - Products - User Printing](https://www.fabsoft.com/Products/universal-print-driver.html) and [FabSoft Universal Printer Driver Wiki](http://wiki.fabsoft.com/index.php?title=FabSoft_Universal_Printer_Driver)

This documentation will cover some of the methods available in the API. Using these capabilities, the API will allow you to:

* [Create the properties available in the workflow.](#Creating-the-properties-available-in-the-workflow)
* [Create a custom filter to clean data.](#Creating-a-custom-modifier-to-alter-data)
* [Prompt the user for information.](#Prompting-the-user-for-information)
* [Submit the printed document to a back-end location/service.](#Submitting-the-printed-document)
* [Refresh the status (For scenarios where the status is not available at the time of submission).](#Refreshing-the-status)

**Note: All classes that implement a class from the API must be Xml Serializable**

# API Samples

## Getting Started

## Creating the properties available in the workflow

To configure the properties available, the **BaseDeliveryWorkflow** class must be inherited and the **GetDefaultWorkflowProperties** method must be overridden. This method will return a list of **BaseProperty**. There are several types of **BaseProperty** that display different options during setup.


***


**Available property types:**

* Static Input Properties
  * StaticNumberProperty - Prompts for a number during configuration.
  * StaticYesNoProperty - Prompts for a Yes/No response during configuration.
  * StaticPasswordProperty - Prompts for a password (masked with *) during configuration. The value is encrypted when saved or serialized.
  * StaticTextProperty - Prompts for static text during configuration.
  * FileSelectionProperty - Prompts for a file path during configuration.
  * FolderSelectionProperty - Prompts for a folder path during configuration.
  * TextSelection - Allows a selection from the printed document during configuration.

* Additional Properties:
  * DynamicVariableProperty - Prompts for a variable selection during configuration. Variables include details from the print event including: username, date, time, and print job title.
  * AnyInputSourceProperty - Allows a selection of text from StaticTextProperty, DynamicVariableProperty, or TextSelection during configuration.

* Special Properties
  * PrinterOutputProperty - Prompts for a printer and settings during configuration.
  * OutputImageTypeProperty - Prompts for an image type and settings during configuration.

* Collection Properties
  * PropertyCollection - Groups other properties together and allows the user to add additional ones to the collection. The results may be concatenated if specified during development.
  * OptionallyConcatenatePropertyCollection - Allows 1 or more properties to be grouped together. During configuration, it is decided whether it will contain more than 1 property and concatenates them automatically.


***

**Sample overloaded GetDefaultWorkflowProperties:**

```
using XpsDriverWizard;
using XpsDriverWizard.Wizard;
using XpsDriverWizard.Wizard.Workflows_v1;
using XpsDriverWizard.Wizard.Workflows_v1.Modifiers;
using XpsDriverWizard.Wizard.Workflows_v1.Properties;

public class NewUpdPlugin : BaseDeliveryWorkflow
{
    public override List<BaseProperty> GetDefaultWorkflowProperties(string jobName, string printerName)
    {
        return new List<BaseProperty> {
                    new PrinterOutputProperty("Printer", "Printer")
                    {
                        JobName = jobName,
                        PrintEnabled = false,
                        UserGenerated = false,
                        IsConfigured = true
                    },
                    new StaticTextProperty("username", "Username")
                    {
                        CanHaveUserInteraction = false
                    },
                    new StaticPasswordProperty("password", "Password")
                    {
                        CanHaveUserInteraction = false
                    },
                    new AnyInputSourceProperty("destination", "Destination")
                    {
                        CanHaveUserInteraction = true,
                    }
        }
    }
}
```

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

## Submitting the printed document

To configure the properties available, the **BaseDeliveryWorkflow** class must be inherited and the **ServiceSubmit** method must be overridden. This method will return a **SubmissionStatus** that indicates the success or failed details. It also determines if the status requires refreshing. To submit the document, a **DocumentRenderer** is used to render the output file (PDF/XPS/TIFF/WORD/etc.). It can also use the properties created by the **GetDefaultWorkflowProperties** as well as user created properties to route the document to the corresponding destination.


***

**Sample overloaded GetDefaultWorkflowProperties:**

```
using XpsDriverWizard;
using XpsDriverWizard.Wizard;
using XpsDriverWizard.Wizard.Workflows_v1;
using XpsDriverWizard.Wizard.Workflows_v1.Modifiers;
using XpsDriverWizard.Wizard.Workflows_v1.Properties;

public class NewUpdPlugin : BaseDeliveryWorkflow
{
    public override SubmissionStatus ServiceSubmit(string jobName, string jobPath, string fclInfo, Dictionary<string, string> driverSettings, Logger externalHandler, Stream xpsStream, int pageIndexStart, int pageIndexEnd, List<PageDimensions> docPageSizes)
    {
        var status = new SubmissionStatus();
        status.Result = false;              

        try
        {

            BaseProperty username = null;
            BaseProperty password = null;
            BaseProperty destination = null;
            OutputImageTypeProperty outputImageType = null;
            
            if (!GetProperty("username", out username, false) || username == null)
            {
                throw new Exception("Missing property: username");
            }
            
            if (!GetProperty("password", out password, false) || password == null)
            {
                throw new Exception("Missing property: password");
            }
            
            if (!GetProperty("destination", out destination, false) || destination == null)
            {
                throw new Exception("Missing property: destination");
            }
                        
            if (!GetProperty("outputImageType", out outputImageType, false) || outputImageType == null)
            {
                throw new Exception("Missing property: outputImageType");
            }
            
            DocumentRenderer renderingConverter = GetRenderer(outputImageType);
            if (renderingConverter != null)
            {
                TempFileStream outputStream = null;
                try
                {
                    try
                    {
                        string tempFolder = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, @"Temp\");
                        Directory.CreateDirectory(tempFolder);
                        outputStream = new TempFileStream(tempFolder);
                    }
                    catch (Exception)
                    {
                        //Ignore - attempt another temp location (UAC may block UI from accessing Temp folder.
                    }

                    if (outputStream == null)
                    {
                        string tempFolder = Path.Combine(Path.GetTempPath(), @"FS_UPD_v4\NewUpdPlugin\");
                        Directory.CreateDirectory(tempFolder);
                        outputStream = new TempFileStream(tempFolder);
                    }

                    renderingConverter.RenderXpsToOutput(xpsStream, outputStream, pageIndexStart, pageIndexEnd, externalHandler);
                    outputStream.Seek(0, SeekOrigin.Begin);

                    string jobId;
                    if (SubmitDocumentWithCustomLogic(outputStream, username.GetResult(), password.GetResult(), destination.GetResult()), out jobId)
                    {
                        status.Result = true;
                        status.Message = "Successfully Submitted";
                        status.StatusCode = 0;
                        status.LogDetails = "Submitted Document with ID: " + jobId + "\r\n";
                    }
                }
                finally
                {
                    if (outputStream != null)
                    {
                        outputStream.Dispose();
                        outputStream = null;
                    }
                }
            }
            
        }
        catch (Exception ex)
        {
            status.Result = false;
            status.Message = "An error has occurred.";
            status.LogDetails = ex.Message;
            status.NotifyUser = true;
            status.StatusCode = 12;
        }

        return status;
    }
    
    private static bool SubmitDocumentWithCustomLogic(System.IO.Stream document, string username, string password, string destination, out string jobId)
    {
        // Custom Code
    }

```

## Refreshing the status

## Marking additional classes for serialization

Since all workflow plugins are required to be XML serializable/deserializable, any class that inherits a class defined by the API will automatically deserialized when necessary. However, there may become a point where a dependent class must also be deserializable. For this scenario, the class should implement the interface **IWizardSerializable**. There are no specific requirements for **IWizardSerializable** as it is only used to identify classes for deserialization.


## Deprecating Workflows/Modifiers/UserPrompts

For backward compatibility, there may be a case where a class is desired to work with existing workflows, but should not allow a new workflow to be created with it. For this scenario, the class should implement the interface **IHideFromWizard**. There are no specific requirements for **IHideFromWizard** as it is only used to identify classes that should no longer appear in the wizard. They will continue to deserialize existing workflow configurations properly, but will avoid future configurations from being created.

# Additional Samples
Additional templates and working samples can be found at: [FabSoft Universal Printer Driver Repositories](https://github.com/fabsoft-upd/)
