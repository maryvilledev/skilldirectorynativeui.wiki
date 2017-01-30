#Navigation
Navigation is done currently using the `react-navigation` library (<https://reactnavigation.org/>).  

The top navigator is a `TabNavigator` and the Home and Skill pages are built on nested `StackNavigator`s.  

When a skill or team member is chosen from its respective page, a new page detailing the item is pushed onto the stack. When insertion and deletion of data is implemented, it will build another layer on top of these stacks.