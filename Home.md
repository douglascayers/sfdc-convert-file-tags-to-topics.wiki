Coming soon!

Getting Started
---------------
1. Install the package
2. Assign yourself the permission set **Convert File Tags to Topics**.
3. Go to the tab **Convert File Tags to Topics**.
  * Select which files whose tags to convert
  * Click Submit button, this launches a background batch apex job

Error Notifications
-------------------

To receive conversion error emails, add your Salesforce user as an [Apex Exception Email Recipient](https://help.salesforce.com/articleView?id=code_apex_exceptions.htm&type=5).
Or, you can periodically monitor the **Tag2Topic Log** object for new records.

If you use a free email service like yahoo, gmail, hotmail, etc. then your email provider may display a warning like "This may be a spoofed message" or "We couldn't verify the actual source".
This is documented at https://help.salesforce.com/articleView?id=Salesforce-Outbound-Emails-Impacted-by-Google-DMARC-Policy-Adoption&language=en_US&type=1.
If you use a work email address, then you might not notice anything.

Resources
---------

See Salesforce documentation to learn more about setting up [Salesforce CRM Content and Libraries](https://help.salesforce.com/articleView?id=collab_admin_crm_content.htm&type=5).