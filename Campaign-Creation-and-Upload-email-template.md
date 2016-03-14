### Following code snippet shows how to create a campaign and upload email template
```c#
#region CampaignCreation
                MailChimpCampaigns campaign = new MailChimpCampaigns();

                //Set the list for campaign
                Recipients recipients = new Recipients()
                {
                    list_id = "List_ID_That_You_Want_To_Implement"
                };

                //Campaign related settings
                Settings campaignSettings = new Settings()
                {
                    subject_line = "Campaign Creation with custom template",
                    title = "Custom template at your door!!! ",
                    from_name = "Shahriar Hossain",
                    reply_to = "shossain@desme.com",
                    template_id = 18073,
                    authenticate = true,
                    auto_footer = false
                };
                Tracking campaignTracking = new Tracking()
                {
                    opens = true,
                    html_clicks = true,
                    text_clicks = true
                };

                //Creating the campaign
                ResultWrapper<Campaign> campaignCreationResult = campaign.CreateCampaignAsync(Enum.CampaignType.regular, recipients, campaignSettings, campaignTracking).Result;

                if (!campaignCreationResult.HasError)
                {
                    ContentSetting cSetting = new ContentSetting();
                    string path = @"C:\Users\Wahid\Documents\Visual Studio 2012\Projects\MailChimp.Api.Net\MailChimp.Api.Net\EmailTemplates\raw_email_01.txt";
                    
                    //MailChimp.Api.Net built in parser for file parsing
                    FileParser parser = new FileParser();

                    //Fill ContentSetting object 
                    cSetting.html = parser.EmailParser(path);

                    //Set new content in server
                    var setContentStatus = campaign.SetCampaignContentAsync(campaignCreationResult.Result.id, cSetting).Result;

                    //checklist for campaign
                    var checkListResult = campaign.GetCheckListAsync(campaignCreationResult.Result.id).Result;

                    if (checkListResult.is_ready)
                    {
                        //Send campaign
                        var sendStatus = campaign.SendCampaignAsync(campaignCreationResult.Result.id).Result;
                    }
                }
                else
                {
                    String.Format("I can't handle it, Best of Luck !");
                }
                #endregion CampaignCreation