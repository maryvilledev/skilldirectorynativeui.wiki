#Navigation
Navigation is done currently using the `react-navigation` library (<https://reactnavigation.org/>).  

The top navigator is a `TabNavigator` and the Home and Skill pages are built on nested `StackNavigator`s.  

When a skill or team member is chosen from its respective page, a new page detailing the item is pushed onto the stack. When a link is clicked, a web viewer is pushed onto the stack atop it.

Forms are a fullscreen modal that can be deployed anywhere with a push of a button.