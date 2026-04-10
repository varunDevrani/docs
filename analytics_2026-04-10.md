
# Analytics

* process of examining raw data to discover meaningful patterns, insights and trends
* analytics and data analytics are synonyms
* it exists beacause without it every decision about your product is a guess


## Routes and their JSON responses 

`GET /analytics/summary?start_date={}&&end_date={}` -> default: today
```
{
	"data": [
		{
			"date": date,
			"all_activities_total": int,
			"all_activities_completed": int,
			"completion_rate": float,
			"skills": {
				"activities_total": int,
				"activities_completed": int,
				"completion_rate": float,
			},
			"morning": {
				"activites_total": int,
				"activities_completed": int,
				"completion_rate": float,
			}	
		},
		....
	]
}
```


`GET /analytics/calendar?start_date={}&&end_date={}` -> default: today
```
{
	"data": [
		{
			"date": date,
			"percent": float
		},
		...
	]
}
```


`GET /analytics/day?start_date={}&&end_date={}` -> default: today
```
{
	"data": [
		{
			"date": date,
			"all_activities_total": int,
			"all_activities_completed": int,
			"completion_rate": float,
			"morning": {
				"confidence_rating": int,
				"activities_total": int,
				"activities_completed": int,
				"completion_rate": float,
				"activities": [
					{
						"name": str,
						"is_priority": bool,
						"is_habit_to_protect": bool,
						"is_completed": bool
					},
					...
				]
			},
			"evening": {
				"mood_rating": int,
				"energy_level": int,
				"win": str,
				"mistake": str,
				"lesson_learned": str,
				"primary_distraction": str
			},
			"skills_section": {
				"activities_total": int,
				"activities_completed": int,
				"completion_rate": float,
				"skills": [
					{
						"name": str,
						"activities": [
							{
								"name": str,
								"is_priority": bool,
								"is_habit_to_protect": bool,
								"is_completed": bool,
								"minutes_practised": int
							},
							...
						]
					},
					...
				]
			}
		},
		...
	]
}
```

`GET /analytics/weekly` -> default: current week
```
{
	"data": {
		"period": {
			"start_date": date,
			"end_date": date
		},
		"metrics": {
			"overall_confidence_rating": float,
			"overall_mood_rating": float,
			"overall_energy_levels": float,
			"total_activities": int,
			"completed_activities": int,
			"completion_rate": float
		},
		"patterns": {
			"most_productive_day": ENUM(["Monday", "Tuesday", ...]),
			"least_productive_day": ENUM(["Monday", "Tuesday", ...])
		},
		"streaks": {
			"current": int,
			"longest": int
		},
		"behaviour": {
			"common_distraction": str,
			"most_missed": ENUM(["Morning". "Evening", "Skill"])
		}
	}
}
```

