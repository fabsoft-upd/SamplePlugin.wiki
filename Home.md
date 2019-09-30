# FabSoft Universal Printer Driver API Overview

The FabSoft Universal Printer Driver (UPD) API allows plugins to control how documents are delivered. In addition to providing the ability to intelligently route the document, methods are available to prompt the user for details, retrieve data from back-end systems, and update statuses repeatedly. Combining these features provide a user-friendly experience that is capable of simplifying complex tasks with great accuracy.

Product documentation (not including the API) is available at: [FabSoft - Products - User Printing](https://www.fabsoft.com/Products/universal-print-driver.html) and [FabSoft Universal Printer Driver Wiki](http://wiki.fabsoft.com/index.php?title=FabSoft_Universal_Printer_Driver)

## Getting Started

**Requirements**

* The API requires that the FabSoft UPD product is installed on your system. 
  * [FabSoft UPD Product Page and Download Link](https://www.fabsoft.com/Products/universal-print-driver.html)
* The FabSoft UPD product requires Windows 8, 8.1, or 10.
* The FabSoft UPD product requires a free 60 day evaluation or a license code.
* <img src="images/warning_b_64.png" width="16" height="16"> Visual Studio must be run as an administrator with elevated rights. Otherwise, it may not have the required permissions to update the files in the FabSoft UPD Plugins folder. To launch it with elevated rights, right click on the Visual Studio shortcut, and select **Run as Administrator**.

***

To begin using the API:
1. A Visual Studio solution should be created. 
2. Within the solution, a project of type **Class Library** should be added. 
3. As the samples provided here are written in C#, C# would be recommended for simplicity. However, VB.NET could also be used.
4. A reference must be added to the project to the file **"C:\Program Files\FabSoft-Driver\Driver_Service\Plugins\FabSoftUpd.dll"**
5. Set the **Copy Local** property of the **FabSoftUpd.dll** reference to **False**.
6. A new class can then be added to the project.
7. Add the `using` statements for the namespaces that will be used.
   * `using XpsDriverWizard;`
   * `using XpsDriverWizard.Wizard;`
   * `using XpsDriverWizard.Wizard.Workflows_v1;`
   * `using XpsDriverWizard.Wizard.Workflows_v1.Properties;`
   * `using XpsDriverWizard.Wizard.Workflows_v1.Modifiers;`
   * `using XpsDriverWizard.Wizard.Workflows_v1.UserPrompts;`

8. Specify that the new class inherits the API's **BaseDeliveryWorkflow** class. For example, if the new class is named `NewUpdPlugin`, the declaration would resemble:  
   * `public class NewUpdPlugin : BaseDeliveryWorkflow`
9. Begin configuring the required properties and methods to build the workflow. Refer the the detailed sections of the documentation for further details and examples.

# API Samples

This documentation will cover some of the methods available in the API. Using these capabilities, the API will allow you to:

* [Specify the general workflow settings.](1.1-Specifying-the-general-workflow-settings)
* [Create the properties available in the workflow.](1.2-Creating-the-properties-available-in-the-workflow)
* [Submit the printed document to a back-end location/service.](1.3-Submitting-the-printed-document)
* [Refresh the status (For scenarios where the status is not available at the time of submission).](1.4-Refreshing-the-status)

* [Create a custom property to configure workflows](2.1-Creating-a-custom-property-to-configure-workflows)
* [Create a custom filter to alter data.](3.1-Creating-a-custom-modifier-to-alter-data)
* [Create a custom prompt for user information.](4.1-Creating-a-custom-prompt-for-user-information)

**Notes:**
* All classes that implement a class from the API must be Serializable/Deserializable by the .NET XmlSerializer
* All classes that implement a class from the API will attempt to be loaded by the product automatically.
  * Because of this, a single Class Library DLL can contain multiple implementations of the API.


Additional Information:

* [How to deprecate Workflows/Modifiers/UserPrompts](5.1-Deprecating-Workflows-Modifiers-UserPrompts)
* [How to include additional classes for deserialization](5.2-Marking-additional-classes-for-deserialization)


# Additional Samples
Additional templates and working samples can be found at: [FabSoft Universal Printer Driver Repositories](https://github.com/fabsoft-upd/)
