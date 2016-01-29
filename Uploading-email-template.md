### Uploading email template 
```C#
    ContentSetting cSetting = new ContentSetting();

    string path = @"file_directory\fileName_with_extension";   

    FileParser parser = new FileParser();

    cSetting.html = parser.EmailParser(path);

    var setContentStatus = campaign.SetCampaignContentAsync(campaignCreationResult.Result.id, cSetting).Result;
```

