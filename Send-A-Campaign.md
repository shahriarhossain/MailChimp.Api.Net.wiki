### Following code shows how to send a campaign

```c#
 #region sendsEmailToCampaign
            MailChimpCampaigns campaign = new MailChimpCampaigns();
            
            //Pull all the campaignList
            var campaignList = campaign.GetCampaignsAsync().Result;

            //Get specific campaign
            var currentCampaign = campaign.GetCampaignByIdAsync("Your-Campaign-Id").Result;

            //Get the send checklist for a campaign            
            //Prior to Mailchimp.Api.Net 1.2.0.3, use GetCampaignContentAsync() method to pull the checklist
            var checkListResult = campaign.GetCheckListAsync("Your-Campaign-Id").Result;

            if (checkListResult.is_ready)
            {
                //Send campaign
                var sendStatus = campaign.SendCampaignAsync("Your-Campaign-Id").Result;
            }
            #endregion sendsEmailToCampaign
'''