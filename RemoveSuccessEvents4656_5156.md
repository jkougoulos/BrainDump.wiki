Describe RemoveSuccessEvents4656_5156 here.

```

auditpol /get /subcategory:"Handle Manipulation"
auditpol /get /subcategory:”Filtering Platform Connection”

auditpol /set /subcategory:"Handle Manipulation" /success:disable
auditpol /set /subcategory:”Filtering Platform Connection” /success:disable

auditpol /get /subcategory:"Handle Manipulation"
auditpol /get /subcategory:”Filtering Platform Connection”
```
