### Following code demonstrate how you can Create a List in Mailchimp

```c#
            MailChimpList myList = new MailChimpList();
            Contact contact = new Contact()
            {
                city = "Dhaka",
                address1 = "This is address1",
                address2 = "This is address2",
                company = "my company name",
                country = "my country",
                phone = "017777",
                state = "NA",
                zip = "96000"
            };

            CampaignDefaults campaignDefaultSettings = new CampaignDefaults()
            {
                from_email = "myEmail@test.com",
                from_name = "My Name",
                language = "English",
                subject = "This is a subject"
            };

            var result = myList.CreateListAsync("my list", contact, "You gave me permission ", campaignDefaultSettings).Result;
'''