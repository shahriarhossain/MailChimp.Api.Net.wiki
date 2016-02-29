### Following code shows how to decompress the tar.gz result file and save its content to a local directory. After decompressing its content it also rename the file name with the batch id.

```c#
        #region decompress tar.gz
            string logDirectory = @"E:\MailChimpLog";
            string extractedFileName = "";
            if (!String.IsNullOrWhiteSpace(newFileName))
            {
                while (true)
                {
                    if (File.Exists(newFileName))
                    {
                        using (Stream stream = File.OpenRead(newFileName))
                        {
                            var reader = ReaderFactory.Open(stream);
                            while (reader.MoveToNextEntry())
                            {
                                if (!reader.Entry.IsDirectory)
                                {
                                    extractedFileName = reader.Entry.Key;
                                    extractedFileName = extractedFileName.Substring(2);
                                    reader.WriteEntryToDirectory(logDirectory, ExtractOptions.ExtractFullPath | ExtractOptions.Overwrite);
                                }
                            }
                        }
                        string expectedFileName = String.Format("{0}.json", batchId);

                        System.IO.File.Move(
                            Path.Combine(logDirectory, extractedFileName),
                            Path.Combine(logDirectory, expectedFileName));
                        break;
                    }
                }
            }
            #endregion decompress tar.gz
```