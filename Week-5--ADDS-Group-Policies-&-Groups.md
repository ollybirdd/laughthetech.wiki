Group Policy

Policies determine what and how users can do things, as well as how the computers within a domain or group are configured. 

To set up group policies, make sure you know how your AD is organized. 

To start, make some groups; you can do this by going into tools and finding the Groups and Users option; once you are in the correct window, navigate to the correct OU and then add a new group. Make the name actually useful and relevant. It will be helpful in the long run. 

To add a new group policy for Users, you'll want to go to the group policy tool; here, navigate to the OU that you want to add policies for. Here, you should select the option to add a new GP. Name it (again, make it descriptive) and then press ok. After that, double click on the policy and then add the groups the policy will apply to. You may also need to remove the Authorized Users group. It will give you an error message if you do this - just press okay. You can then edit what the policy will do by right-clicking on the policy and selecting edit. You can then navigate through the options to make the policy work. 

To add a new group policy for Computers, navigate to the computer OU that you want to apply this to. You may then add the group policy within that OU. Steps to edit this policy are much the same as the User policies. 

Things:
*Different types of group policies
*AD organization methods