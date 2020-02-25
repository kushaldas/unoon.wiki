This is an ongoing work.

Currently available at `new_ui_idea1` branch of this repo.

![](https://kushaldas.in/images/unoon_new_design.gif)


## The notifications

The idea is to use the system notification system to notify the user, this case `org.freedesktop.Notifications`.

- :question: As the desktop application is running as `root` user, it can not show the `notification` to the normal `user`.

- :heavy_check_mark: works with this `su - kdas -c 'DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus notify-send -u critical "File Accessed" "/home"'`