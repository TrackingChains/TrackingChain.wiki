This service can scale and have as many instances as desired. Through a configuration file present in appsettings.json, it is possible to establish which accounts will be associated with the running instance of the worker.  
  
Each configured account will monitor the Pending, and when it detects a compatible profile, it will lock it (to notify all other accounts that an operation is already in progress) The service will monitor the outcome of the previously executed transaction. In the event of a successful outcome, it will update the Registry with the details of the operation. From that point onward, the Triage, Pool, and Pending can be removed, and their status will be changed to "Completed." This indicates that the Registry now contains all the relevant data and transaction history..

```json
  "Checker": {
    "Accounts": [
      "6F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "5F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "4F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "8F8E591B-6A9C-486E-AB2B-2B42ABBF5B23",
      "9F8E591B-6A9C-486E-AB2B-2B42ABBF5B23"
    ]
  }
```  
In this example, we have associated 5 accounts with the instance, which should be listed in the Accounts table.

