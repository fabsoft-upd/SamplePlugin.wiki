## Custom Workflow - Submitting the printed document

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