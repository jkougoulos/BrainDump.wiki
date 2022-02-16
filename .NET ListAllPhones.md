Describe .NET ListAllPhones here.

in linqpad, assuming we've already built AXLApiService.dll using wsdl

```
	AXLAPIService axl = new AXLAPIService(host, user, pass );
	
	Console.WriteLine( "AXL service initialized!");
	
	ListPhoneReq req = new ListPhoneReq();
	ListPhoneReqSearchCriteria reqs = new ListPhoneReqSearchCriteria();
	LPhone tags = new LPhone();
	
	 reqs.name = "%" ; // could be something like "SEP%" instead

	 tags.description = "";
	 tags.model = "";
	 tags.name = "";
	 
	 XFkType fkuser = new XFkType();
	 fkuser.Value = "";
	 tags.ownerUserName = fkuser ;
	 
	 //req.first = 50;
	 //req.firstSpecified = true;
	 
	 //req.skip = 10;
	 //req.skipSpecified = true;
	 
	 req.searchCriteria = reqs ;
	 req.returnedTags = tags; 
	
	
	ListPhoneRes phones = axl.listPhone( req );
	var phonelist = phones.@return ;
	
	
	Console.WriteLine( "Got "+ phonelist.Count() + " phones from Admin XML!");
	
	phonelist.Dump();
```
