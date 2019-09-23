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
