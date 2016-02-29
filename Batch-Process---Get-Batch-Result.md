### Following code shows how to fetch batch result for batch process. 

#### Note: before you run this code make sure you have run the batch process once. 

```c#
#region Get Batch Result for By ID
            var batchId = batchResult.Result.id;   //here, batchResult is the object that we got after running our batch  process
            string newFileName = "";
            if (batchId != null)
            {
                var result = goBatch.GetBatchReportById(batchId).Result;
                Thread.Sleep(2000);

                if (result.errored_operations > 0)
                {
                    string detailsReportForIssueTrackingURL = result.response_body_url.ToString();
                    newFileName = @"E:\" + batchId + ".tar.gz";
                    FileDownloader.download(detailsReportForIssueTrackingURL, newFileName);
                }
                else
                {
                    string detailSuccessReportURL = result.response_body_url.ToString();
                }
            }
#endregion Get Batch Result for By ID
```