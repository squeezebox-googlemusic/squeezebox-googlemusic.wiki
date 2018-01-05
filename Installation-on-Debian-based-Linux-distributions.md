1. You will need a Google account and some music and/or playlists in
   your library. If you want to use Google Music All Access features
   you will need a subscription to this service.

1. Install the required packages using `apt-get`:
    ```
         sudo apt-get install python-dev python-pip libio-socket-ssl-perl libinline-python-perl
    ```

1. Install [gmusicapi](https://github.com/simon-weber/gmusicapi)
   using `pip` by running:

   ```
     sudo pip install gmusicapi==11.0.0
   ```

1. Go to the plug-in settings page and set your Google username and
   password for the Google Music plug-in.

   **Note**: If you have 2-Step Vertification enabled on your account, you'll
   need to generate and use an application-specific password instead of your
   regular password. Follow the instructions in this [support page](https://support.google.com/accounts/answer/185833)
   to generate an App Password for the Google Music plug-in.

1. The mobile device ID is a 16-digit hexadecimal string (without a
   '0x' prefix) identifying an Android device or a string of the form
   `ios:01234567-0123-0123-0123-0123456789AB` (including the `ios:`
   prefix) identifying an iOS device you must already have registered
   for Google Play Music. On Android you can obtain this ID by dialing
   `*#*#8255#*#*` on your phone (see the aid) or using this
   [App](https://play.google.com/store/apps/details?id=com.evozi.deviceid)
   (see the Google Service Framework ID Key). You may also use the
   script `mobile_devices.py` to list all registered devices. If your
   Android or iOS device is already registered, you may leave the
   field `Mobile Device ID` empty. It will be filled in automatically
   after setting the username and password.

   **Note**: A registered PC MAC address will not work as a mobile
     device ID.

1. Enable All Access if you have an All Access subscription.

1. You will find the plug-in in the 'My Apps' section of the
   squeezebox menu.