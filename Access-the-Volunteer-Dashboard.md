The `volunteer dashboard`, formerly known as the `admin panel`, is a large part of our development efforts. To access the dashboard locally, follow these instructions:

1. Set up `the-website` locally and run `pnpm dev`
    - **Note:** please ensure you have a correct `.env`; refer to the README for more information.
2. Visit `https://localhost:3000` and be served the PV home page
    - If you are signed in, please visit the account page to sign out first, then continue the below.
3. Allow third-party cookies for `localhost` and `dev.progressivevictory.win` subdomains
    - The process for this varies wildly between browsers.
    - There should be an entry in the `Privacy & Security` section of your browser's settings.
    - You should add exceptions for the following domains:
      - https://devapi.progressivevictory.win
      - http://localhost:3000
    - **Note:** In Zen, you will also need to click the shield to disable tracking protection for the `localhost` domain as well:
    - <img width="116" height="126" alt="image" src="https://github.com/user-attachments/assets/9db281e9-98b4-475e-915a-d4aac7dd6711" />


4. Open your browser's developer tools (`Ctrl`+`Shift`+`i` in most browsers)
5. Navigate to the `Network` tab, shown here:
  - <img width="599" height="604" alt="image" src="https://github.com/user-attachments/assets/7ae4cf61-5266-4b6b-ba5f-0d115192adf5" />
6. Type "`auth`" in the search bar:
  - <img width="397" height="84" alt="image" src="https://github.com/user-attachments/assets/11ac8871-6a91-4545-9db5-b898547880f5" />
7. Log in
8. Follow the Discord login flow until you arrive back on the PV home page
9. You should now see an entry in the filtered network tab; click on it to reveal more information
    - <img width="1100" height="260" alt="image" src="https://github.com/user-attachments/assets/9fc356fa-1cff-4076-a8bd-74484763b116" />
10. Go to the `Response` tab
11. Copy your `userId` from the response
    - <img width="327" height="116" alt="image" src="https://github.com/user-attachments/assets/783eb8c7-e0e6-420c-a53f-8454f02bec6b" />
12. Visit your account page and sign out
    - **Note:** If you have not yet, you may need to fill out the intake form.
      - This information will be available as part of our dev dataset, so **only provide the information you are comfortable with everyone having**, and use fake data to fill in the required fields otherwise.
      - After submitting your data, you will see the phone verification stage; you do not need to fill this out. Instead, clear the cookies for the page to log out that way.
13. In a new tab, open the Swagger documentation
    - If you have a local version of `the-api` running, that will be at `http://localhost:8080/docs`
    - Otherwise, that will be at `https://devapi.progressivevictory.win/docs`
14. Scroll down to the `users` section
15. Click on the entry for `PATCH /users/:userId`
16. Click `Try it out` in the top right corner
17. Input your user ID, copied from step 11, into the parameter field
18. In the big box, enter the following:

```json
{
  "roles": [ 1 ],
  "onboardingStage": "joined"
}
```
19. <img width="1063" height="753" alt="image" src="https://github.com/user-attachments/assets/b2573222-fbb1-4e33-a6ad-1fb59ed4fb96" />
20. Click `Execute`
21. Scroll down to the "Server Response" section
    - <img width="1054" height="548" alt="image" src="https://github.com/user-attachments/assets/6023ee0c-b919-4835-bfc8-791eeefcf9b5" />

    - If you get a status of `200`, you are done! You can sign in on the site and you will have access to the `Volunteer Dashboard`
    - If you get anything else - notably a `401` - reach out to a member of leadership for troubleshooting assistance.