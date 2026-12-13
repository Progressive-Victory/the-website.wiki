The `volunteer dashboard`, formerly known as the `admin panel`, allows access to a large portion of the website that many of our tickets focus on. In this dev environment, it is necessary to set up an "admin" account that gives access to all pages of the website. To access the dashboard locally, follow these instructions:

## Creating the Dev Account

1. Allow third-party cookies for `localhost` and `dev.progressivevictory.win` subdomains
    - The process for this varies wildly between browsers.
    - There should be an entry in the `Privacy & Security` section of your browser's settings.
    - You should add exceptions for the following domains:
      - https://devapi.progressivevictory.win
      - http://localhost:3000
    - **Note:** In Zen, you will also need to click the shield to disable tracking protection for the `localhost` domain as well:
    - <img width="116" height="126" alt="image" src="https://github.com/user-attachments/assets/9db281e9-98b4-475e-915a-d4aac7dd6711" />
2. Visit `https://dev.progressivevictory.win`
3. Attempt to log in like you would on the normal PV website. You will use your same Discord login that you use for the server.
4. Follow the Discord login flow and you should reach the Onboarding form if you have not created an account on dev yet.
5. If this is your first time, fill out the Onboarding Form like example shown below and press submit. Some notes:
    - This data is completely fake and not used by PV in any way, so you can fill out whatever you want for the name and pronouns if you don't want to share your real info.
    - The birth date MUST BE AT LEAST 18 YEARS OLD! If you don't put a birthday in that's older than 18, it will prevent you from progressing just like the real website.
    - The zip code must be a valid format zip code. Feel free to use 90210 or some other popular zip code.
    - The phone number is not required to be a real phone number, however you can save some time by using a real phone number that you can receive an SMS on. You can change this later to a fake number once you can access the volunteer dashboard.
    - Check the boxes for residency, terms and conditions, and the mobile sms message. You will not receive this verification code and that's okay.
<img width="839" height="615" alt="image" src="https://github.com/user-attachments/assets/bd9b14d2-84d8-42e5-a5d9-6532a56b2a14" />

6. You will reach the SMS verification screen. 

    - If you entered in a real SMS phone number, enter the verification code you receive. This will automatically add you to the PV Dev Discord server.
    - If you did not enter in a real SMS phone number, send a message in the `the-website` repo chat and a Senior Developer will set your `onboardingStage` to `verified` for the `userId` you will obtain in the steps below. This bypasses the SMS requirement. You will be stuck at this screen until that is completed. Once it is set, log back in and it will add you to the Dev Discord server.

<img width="438" height="383" alt="image" src="https://github.com/user-attachments/assets/69d055de-e377-4524-8a63-9871d1f89de2" />

## Obtaining the `userId`

7. Open your browser's developer tools (`Ctrl`+`Shift`+`i` in most browsers)
8. Navigate to the `Network` tab, shown here:
  - <img width="599" height="604" alt="image" src="https://github.com/user-attachments/assets/7ae4cf61-5266-4b6b-ba5f-0d115192adf5" />
9. Type "`auth`" in the search bar:
  - <img width="397" height="84" alt="image" src="https://github.com/user-attachments/assets/11ac8871-6a91-4545-9db5-b898547880f5" />
10. You should now see an entry in the filtered network tab; click on it to reveal more information
    - <img width="1100" height="260" alt="image" src="https://github.com/user-attachments/assets/9fc356fa-1cff-4076-a8bd-74484763b116" />
11. Go to the `Response` tab
12. Copy your `userId` from the response. You will use this `userId` often when testing, so it is recommended to save this in a note somewhere.
    - <img width="327" height="116" alt="image" src="https://github.com/user-attachments/assets/783eb8c7-e0e6-420c-a53f-8454f02bec6b" />

## Getting Access to the Volunteer Dashboard

13. Send a message in the `the-website` repo chat requesting access to the Volunteer Dashboard. A Senior Developer will perform the following steps for you:
    - Navigate to the Volunteer Dashboard on an account that has access to it.
    - In the Members tab, find the user account requesting access and click it to open the details pane on the right. Press `Edit`.

    - <img width="1835" height="490" alt="image" src="https://github.com/user-attachments/assets/8f8bd09c-5947-443d-9299-9bf44f37c45d" />

    - Scroll to the bottom and add the `Admin (Don't Touch)` position. Scroll back up and press `Save Changes`.

    - <img width="935" height="235" alt="image" src="https://github.com/user-attachments/assets/0f6e8256-e09d-403b-8e08-f96866c16f49" />

14. Once the above steps are complete, you can log back in and the `Volunteer Dashboard` button should now be available on the main `Account Dashboard` page.
<img width="1111" height="594" alt="image" src="https://github.com/user-attachments/assets/5b55f7e0-8006-4b69-adfc-56d18b090830" />

15. Now that you have the `Admin (Don't Touch)` role, you are now capable of accessing all pages and editing anything on the website. It also gives your `userId` the permissions to use the Swagger API (devapi.progressivevictory.com/docs) for testing purposes. Be mindful when testing as edits to the dev data may potentially cause issues for your fellow developers.



## Conclusion

Now that your dev user account is set up, you should now be able to set up your environment locally by using [the-local-setup](https://github.com/Progressive-Victory/the-local-setup) or your own custom dev environment. This user will work on all `public` setups pointing to `devapi.progressivevictory.win`.

When first creating your dev account, it may get deleted or overwritten as new builds are pushed, so you may have to repeat this process again until your account has been present through enough pull requests and will persist, but this is rare.

If you have any further questions or need assistance, reach out in `the-website` repo chat!