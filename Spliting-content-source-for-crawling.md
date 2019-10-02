## Step-by-step guide
Crawl the host named site collections separately.

## The actions :

Deleted existing content sources referring to my HNSCs
Enable a property of the SSA called AllowCrawlHostHeader:

Powershell

`$ssa = Get-SPEnterpriseSearchServiceApplication "Search Service Application"`

`$ssa.SetProperty("AllowCrawlHostHeader",1)`

`$ssa.Update()`

Do not run during business hours

Restarted the SharePoint Search Host controller service in Services.msc
 
Created a new content source:

Crawl settings --> Only crawl the Site Collection of each start address

As we had a site\web application URL which has 8945 Lists, we had to increase the timeout settings.
a) To increase http runtime timeout you will need to modify the web.config file for the SharePoint Website. 

Open web.config in Notepad and then scroll down to the system.web > httpRuntime element (about half way down the file). 

To increase the timeout, add the executionTimeout attribute to the httpRuntime element with a value of the number of seconds for the timeout. 

For example, to increase the timeout to 5 minutes, add an executionTimeout of 300 like this:

web.config
<httpRuntime maxRequestLength="51200" executionTimeout="300" />
b) Configure time-out values for crawler connections in SharePoint Server to 3 minutes following steps given in

https://docs.microsoft.com/en-us/sharepoint/search/configure-time-out-values-for-crawler-connections

Ran a full crawl.