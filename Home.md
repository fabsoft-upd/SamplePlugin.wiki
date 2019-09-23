# FabSoft Universal Printer Driver API Overview

The FabSoft Universal Printer Driver (UPD) allows plugins to control how documents are delivered. In addition to providing the ability to intelligently route the document, methods are available to prompt the user for details, retrieve data from back-end systems, and update statuses repeatedly. Combining these features provide a user-friendly experience that is capable of simplifying complex tasks with great accuracy.

Product documentation (not including the API) is available at: [FabSoft - Products - User Printing](https://www.fabsoft.com/Products/universal-print-driver.html) and [FabSoft Universal Printer Driver Wiki](http://wiki.fabsoft.com/index.php?title=FabSoft_Universal_Printer_Driver)

This documentation will cover some of the methods available in the API. Using these capabilities, the API will allow you to:

* [Create the properties available in the workflow.](#Creating-the-properties-available-in-the-workflow)
* [Create a custom filter to clean data.](#Creating-a-custom-filter-to-clean-data)
* [Prompt the user for information.](#Prompting-the-user-for-information)
* [Submit the printed document to a back-end location/service.](#Submitting-the-printed-document)
* [Refresh the status (For scenarios where the status is not available at the time of submission).](#Refreshing-the-status)

# API Samples

## Getting Started

## Creating the properties available in the workflow

To configure the properties available, the 'GetDefaultWorkflowProperties' method must be overridden. This method will return a list of 'BaseProperty'. There are several types of 'BaseProperty' that display different options during setup.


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
    using XpsDriverWizard.Wizard.Workflows_v1.Modifiers;
    using XpsDriverWizard.Wizard.Workflows_v1.Properties;

    public class NewUpdPlugin : XpsDriverWizard.Wizard.Workflows_v1.BaseDeliveryWorkflow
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

## Creating a custom filter to clean data

## Prompting the user for information

## Submitting the printed document

## Refreshing the status

# Additional Samples
Additional templates and working samples can be found at: [FabSoft Universal Printer Driver Repositories](https://github.com/fabsoft-upd/)
