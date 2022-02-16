Describe SeeAllAlertsForAClass here.

```
Get-SCOMClass -DisplayName "*DA NAME*" | Get-SCOMClassInstance | %{$_.GetRelatedMonitoringObjects()} | %{$_.GetMonitoringRelationshipObjects()} | %{$_.TargetMonitoringObject} | Get-SCOMAlert -ResolutionState 0
```
