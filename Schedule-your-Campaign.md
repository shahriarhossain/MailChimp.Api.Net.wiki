Scheduling is a feature which does not ship officially with mailchimp api v3.0 , but it was there on api v2.0 . The officall recommend to use the v2.0 for this feature. 

To set schedule for your campaign you have to pass the date in UTC format. 

Here is the code sample :
=========================
```c#
MailChimpCampaigns campaign = new MailChimpCampaigns();
             
DateTime dt = new DateTime(2016, 01, 29, 10, 28, 00, DateTimeKind.Utc);

var schedule = campaign.ScheduleCampaignAsync(campaignId, dt).Result;
```