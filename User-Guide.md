This document is intended for any application user.

### Run the application
* Follow the steps in the [deployment guide](https://github.com/kstetar/CS690-GuestManager/wiki/Deployment-Guide) to run locally.

### Usage
* On main menu (initial screen), select from options 1-3, or 0 to exit

* Select 1 to Create a New Guest
     * Enter guest's first name, then press Enter
     * Enter guest's last name, press Enter again
     * You will get a [Success] message confirming the guest was created
     * Press any key to return to main menu

* Select 2 to Update any Existing Guest
     * You will be given a numbered list of guests to select from, or 0 to go back
     * Enter number corresponding to the guest to update, and press Enter
     * Enter 1 to Update RSVP status, and press Enter
     * Enter number corresponding to Guest's status and press enter
     * You will see a [Success] message, press any key to return to Guest's listing
          * You may enter 1, then Enter again to update, or
          * You may enter 2, then Enter to Remove the Guest
               * you will be prompted 'y / n' to confirm, then press enter
               * if `y` you will see a [Success] message
                    * Press any key to return to Guest Directory
               * if `n` you will return to Guest's listing
          * You may enter 0 to return to the Guest Directory
          * Enter 0 again to return to main menu

* Select 3 to View Event Summary
     * You will see a listing of all invited Guests
     * This is followed by a Headcount for Confirmed guests and Pending guests
     * This is followed by a count of Dietary restrictions for Confirmed guests only
     * Press any key to return to main menu

* Select 0 to exit
