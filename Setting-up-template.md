###  Setting up template from gallery
```C#
ContentTemplate template = new ContentTemplate()
{
   id = "18073"  //Put your template id that you want to use
};
var setContentStatus = campaign.SetCampaignContentAsync(campaignCreationResult.Result.id, template).Result;
```