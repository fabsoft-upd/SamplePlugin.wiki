# FabSoft Universal Printer Driver API Overview

The FabSoft Universal Printer Driver (UPD) allows plugins to control how documents are delivered. In addition to providing the ability to intelligently route the document, methods are available to prompt the user for details, retrieve data from back-end systems, and update statuses repeatedly. Combining these features provide a user-friendly experience that is capable of simplifying complex tasks with great accuracy.

Product documentation (not including the API) is available at: [FabSoft - Products - User Printing](https://www.fabsoft.com/Products/universal-print-driver.html) and [FabSoft Universal Printer Driver Wiki](http://wiki.fabsoft.com/index.php?title=FabSoft_Universal_Printer_Driver)

## Getting Started


# API Samples

This documentation will cover some of the methods available in the API. Using these capabilities, the API will allow you to:

**Note: All classes that implement a class from the API must be Serializable/Deserializable by the .NET XmlSerializer**

* [Create the properties available in the workflow.](Creating-the-properties-available-in-the-workflow)
* [Create a custom filter to clean data.](Creating-a-custom-modifier-to-alter-data)
* [Prompt the user for information.](Prompting-the-user-for-information)
* [Submit the printed document to a back-end location/service.](Submitting-the-printed-document)
* [Refresh the status (For scenarios where the status is not available at the time of submission).](Refreshing-the-status)

Additional Information:

* [Deprecate Workflows/Modifiers/UserPrompts](Deprecating-Workflows-Modifiers-UserPrompts)
* [Marking additional classes for deserialization](Marking-additional-classes-for-deserialization)


# Additional Samples
Additional templates and working samples can be found at: [FabSoft Universal Printer Driver Repositories](https://github.com/fabsoft-upd/)
