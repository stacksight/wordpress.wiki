# A brand new structure

## Main structure and an idea
There is a containter that describes a category of the information (json key is **category**), such as:

* security
* seo
* backup

The container holds any amount of visual widgets.
### Container strusture
```javascript
[
	{
		category: 'security', // could be security, seo, backup
		title: 'Great Security Plugin',
		desc: 'For information, updates and documentation, please visit the AIO WP Security & Firewall Plugin Page', // Optional
		widgets: [
			widget_structure1: ...,
			widget_structure2: ...,
			widget_structure3: ...
		],
		// plugin main settings url
		plugin_url: 'http://stacksight.io/wp-admin?plugin=stacksight'
	},
	{

	},
	{

	}
]

```


## There are following types of widgets so far:
1\. **meter** (current and max points, nice loking, encouraging to gain the points)

### Meter strusture

```javascript
{
	type: 'meter',
	title: 'Security Strength Meter', 
	desc: 'For information, updates and documentation, please visit the AIO WP Security & Firewall Plugin Page', // Optional
	order: 1, 		// specifies the block sequence (the place in DOM). Optinal
	group: 1, 		// specifies the group where the widget will be rendered.
					// lets sey for meter widget where will be 2 checklists but they should be display in once parent DOM container. Optinal
	point_max: 470,	// max available points to gain
	point_cur: 35,	// current amount of the points
	// plugin secific settings url
	plugin_url: 'http://stacksight.io/wp-admin?plugin=stacksight&dir=meter'
}

```

2\. **checklist** (clearly specifies what you have and do not)

### Checklist strusture

```javascript
{
	type: 'checklist',
	title: 'Security Strength Meter', 
	desc: 'For information, updates and documentation, please visit the AIO WP Security & Firewall Plugin Page', // Optional
	order: 2, 		// specifies the block sequence (the place in DOM). Optinal
	group: 1, 		// specifies the group where the widget will be rendered.
					// in this particular case "group 2" means it related to meter above
					// so it will be within single parent DOM element4
	checklist: [
		{
			state: 0, 	// 0 or 1
			// name of the item
			name: 'Firewall not active',
			// Optional
			desc: 'For information, updates and documentation'
		},
		{
			state: 1, 	// 0 or 1 for completed or not the action
			// name of the item
			name: 'File permissions wrong',
		},
	],
	// plugin secific settings url
	plugin_url: 'http://stacksight.io/wp-admin?plugin=stacksight&dir=option-settings'
}

```