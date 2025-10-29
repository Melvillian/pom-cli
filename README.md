# pom-cli

A simple program to lock your screen and leave a desktop notification `message` after some number of `minutes`

## Setup

`git clone git@github.com:Melvillian/pom-cli.git`

## Running

`cargo run <message> <minutes>`

For example:

`cargo run "go to standup meeting" 30`

Then, 30 minutes from now, your screen will lock and the text "go to standup meeting" will appear in a [System Notification](https://static1.howtogeekimages.com/wordpress/wp-content/uploads/2020/11/Notifications-in-Notification-Center-in-macOS-Big-Sur.png).

The process automatically runs in the background (daemonizes), so you can continue using your terminal immediately.



