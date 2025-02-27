## Profile

* Create new profile
* Query profile (except email and password)
* Change name
* Change photo
* Change personal metrics
* Change profile level of activity
* Change level of activity of a day (higher priority)
* Change fitness goal
* Change password
* Change email

## Recipe

* Create/modify recipe
* Query recipe
* List recipes
* Search recipe by name, nutritional decomposition, duration and food

## Food and Meals

* Create/modify food
* Add type of metric to a food: grams or milliliters
* Add food to a meal in a day with a metric and a metric value
* Add meals to a day
* Mark meal as “cheat meal”
* Add arbitrary number of calories and nutritional decomposition to a meal

## Query Days

* Query general daily nutritional decomposition goal
* Query specific nutritional decomposition goal for a day (if the activity level of that day is different than the general activity level)
* Query a range of full days with its activity level, nutritional decomposition goals, and all its meals with all its foods. Also, the day and each meal must show the current total nutritional decomposition based on all current meals food servings. Also, each food must come with its own total nutritional decomposition calculation based on the type of metric and metric value.

## Body Metrics

* Add/change daily body metrics

## Query Data

* Query daily/weekly/monthly weight, fat and muscle and cheat meals by range of dates. Considerations:
    * If weekly/monthly, just return the last daily metric of that week/month.
    * If weekly/monthly, return if there was any cheat meal at all
* Query daily/weekly/monthly weight, total calorie intake, total calories burnt, and cheat meals by arbitrary range of dates. Considerations:
    * If weekly/monthly, calculate aggregate calorie intake and calories burnt for that week/month.
    * If weekly/monthly, just return the last daily weight of that week/month.
    * If weekly/monthly, return if there was any cheat meal at all
* Query arbitrary daily/weekly/monthly metrics by arbitrary range of dates. The possible metrics are: weight, fat, muscle, total calorie intake, total calories burnt and cheat meals. Considerations:
    * If weekly/monthly, calculate aggregate calorie intake and calories burnt for that week/month.
    * If weekly/monthly, just return the last daily metric of that week for each week.
    * If weekly/monthly, return if there was any cheat meal at all