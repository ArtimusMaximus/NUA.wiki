## How view Traffic Rules
1. Go to the Traffic Rules page by:
* Clicking the hamburger menu and selecting Traffic Rules
2. Traffic Rules are listed. If no rules are in NUA, you'll see the message "No data in db yet"

## Create a new Traffic Rule
1. From the Traffic Rules page, click the "Create New Rule" button. This will load the app page.
2. From the app page, select an App Category from the dropdown.
3. You can choose to manage an entire category by selecting the "Manage [category name] Category" button. To manage specific apps, check the box for each app, switching between categories as needed to select the preferred combination of apps. When you're satisfied with your selection, select the "Manage Selected Apps" button.
4. In the popup screen, add a description for this traffic rule, such as "Jenny's Streaming".
5. Choose whether this rule will block or allow traffic to these apps. 
6. Select all the devices which this rule should apply to. 
7. Click "Create Rule"
8. Navigate back to the Traffic Rules page to view your rule[s]

## Import Rules from your UniFi gateway
1. From the Traffic Rules page, click Import UniFi Rules.
2. Check the box for the rule or rules which should be imported.
3. Click the import button to proceed with rule import.
4. This rule will now be visible in NUA on the Traffic Rules page

## Delete a Traffic Rule
This option will remove the traffic rule from both NUA and from your UniFi device.
1. From the Traffic Rules page, click the body of the rule, between the name and action button to expand this rule. 
2. Once expanded, click the red "Delete" button to delete this traffic rule from both NUA and from your UniFi device.

## Unmanage a Traffic Rule
This option will remove this traffic rule from NUA, but the traffic rule will remain on your UniFi device.
1. From the Traffic Rules page, click the body of the rule, between the name and action button to expand this rule.
2. Once expanded, click the blue "Unmanage App" button to remove this rule from NUA, while leaving the rule on UniFi.