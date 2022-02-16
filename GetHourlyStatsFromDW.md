Describe GetHourlyStatsFromDW here.

For all Distributed Apps / last 2 calendar years


c# / LINQ / DB is OperationsManagerDW
```
VManagedEntity
.Where( k => k.FullName.StartsWith("Service_") )
.Join( VStateHourlyFull, x => x.ManagedEntityRowId , y => y.ManagedEntityRowId, (x,y) =>
	new {
		ServiceName = x.DisplayName,
		FullName = x.FullName,
		RepDateTime = y.Date.AddHours( Convert.ToInt32(y.Time.Substring(0,2)) ).AddHours(2),
		RepTime = ((Convert.ToInt32(y.Time.Substring(0,2)) + 2) % 24),
		MonitorRowID = y.MonitorRowId,
		EntityID = y.ManagedEntityRowId,
		White = Math.Round(Convert.ToDouble( y.InWhiteStateMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		Green = Math.Round(Convert.ToDouble( y.InGreenStateMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		Red = Math.Round(Convert.ToDouble( y.InRedStateMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		Yellow = Math.Round(Convert.ToDouble( y.InYellowStateMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		Disabled = Math.Round(Convert.ToDouble( y.InDisabledStateMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		HealthUnavail = Math.Round(Convert.ToDouble( y.HealthServiceUnavailableMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		PlannedMaint = Math.Round(Convert.ToDouble( y.InPlannedMaintenanceMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero),
		UnPlannedMaint = Math.Round(Convert.ToDouble( y.InUnplannedMaintenanceMilliseconds / 3600000.0) ,2, MidpointRounding.AwayFromZero)
	}
	)
.Where(l => l.White == 0 )
.Where( l => l.RepDateTime.Year == DateTime.Now.Year || l.RepDateTime.Year == DateTime.Now.Year - 1 )
.Where(l => l.MonitorRowID == 1)
.OrderBy(l => l.ServiceName)
.ThenByDescending( l => l.RepDateTime )
```

SQL:
```
-- Region Parameters
DECLARE @msPerHour Float = 3600000
DECLARE @roundDigits Int = 2
DECLARE @healthMonitorID Int = 1
DECLARE @svcPrefix NVarChar(100) = 'Service~_%'
DECLARE @thisYear Int = YEAR(GETDATE())
DECLARE @lastYear Int = @thisYear - 1
-- EndRegion
SELECT 
 [t2].[DisplayName] AS [ServiceName], [t2].[FullName], [t2].[value] AS [RepDateTime], Convert(Time,[t2].[value]) AS [RepTime], [t2].[MonitorRowId] AS [MonitorRowID], [t2].[ManagedEntityRowId] AS [EntityID], [t2].[value3] AS [White], [t2].[value4] AS [Green], [t2].[value5] AS [Red], [t2].[value6] AS [Yellow], [t2].[value7] AS [Disabled], [t2].[value8] AS [HealthUnavail], [t2].[value9] AS [PlannedMaint], [t2].[value10] AS [UnPlannedMaint]
FROM (
	    SELECT 
			[t0].[DisplayName], 
			[t0].[FullName], 
			DATEADD(hour, DATEDIFF(hour, GETUTCDATE(), GETDATE()),[t1].[DateTime]) as [value],
			[t1].[MonitorRowId], 
			[t1].[ManagedEntityRowId],
			round((CONVERT(Float,[t1].[InWhiteStateMilliseconds])) / @msPerHour, @RoundDigits) AS [value3], 
			round((CONVERT(Float,[t1].[InGreenStateMilliseconds])) / @msPerHour, @RoundDigits) AS [value4], 
			round((CONVERT(Float,[t1].[InRedStateMilliseconds])) / @msPerHour, @RoundDigits) AS [value5], 
			round((CONVERT(Float,[t1].[InYellowStateMilliseconds])) / @msPerHour, @RoundDigits) AS [value6], 
			round((CONVERT(Float,[t1].[InDisabledStateMilliseconds])) / @msPerHour, @RoundDigits) AS [value7], 
			round((CONVERT(Float,[t1].[HealthServiceUnavailableMilliseconds])) / @msPerHour, @RoundDigits) AS [value8], 
			round((CONVERT(Float,[t1].[InPlannedMaintenanceMilliseconds])) / @msPerHour, @RoundDigits) AS [value9], 
			round((CONVERT(Float,[t1].[InUnplannedMaintenanceMilliseconds])) / @msPerHour, @RoundDigits) AS [value10]
	    FROM [vManagedEntity] AS [t0]
		    INNER JOIN [vStateHourlyFull] AS [t1] ON [t0].[ManagedEntityRowId] = [t1].[ManagedEntityRowId]
		WHERE
			[t1].[InWhiteStateMilliseconds] = 0 
	) AS [t2]

WHERE 
	[t2].[MonitorRowId] = @healthMonitorID AND
	(YEAR( [t2].[value] ) = @thisYear OR [t2].[value] = @lastYear) AND
	[t2].[FullName] LIKE @svcPrefix ESCAPE '~'
ORDER BY [ServiceName], [RepDateTime] DESC
```
