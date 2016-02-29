### Following code demonstrate how to run batch process to add multiple people with one single request

```c#
  RootBatch batchObj = new RootBatch();
            MCMember member = new MCMember();
            for (int i = 100; i < 350; i++)
            {
                member.email_address = String.Format("test{0}@test.com", i);
                member.email_type = "html";
                member.language = "English";
                member.status = SubscriberStatus.subscribed.ToString();

                var settings = new JsonSerializerSettings
                {
                    NullValueHandling = NullValueHandling.Ignore,

                    Converters = new List<JsonConverter> 
                    { 
                        new IsoDateTimeConverter()
                        {
                            DateTimeFormat= "yyyy-MM-dd HH:mm:ss"
                        }
                    }

                };

                var myContentJson = JsonConvert.SerializeObject(member, settings);

                SingleOperation singleOpt = new SingleOperation();
                singleOpt.method = "POST";
                singleOpt.path = String.Format("/{0}/{1}/{2}", TargetTypes.lists, "YOUR LIST ID GOES HERE", SubTargetType.members);
                singleOpt.operation_id = String.Format("{0}", i);
                singleOpt.body = myContentJson;

                batchObj.operations.Add(singleOpt);
            }

            MailChimpBatch goBatch = new MailChimpBatch();

            var batchResult = goBatch.PostBatchOperationAsync(batchObj).Result;
            Thread.Sleep(9000);  //This line is important. 
'''