1. _Mobile version, tablet, and desktop: All versions must be pixel perfect; an overly zoomed-in page or a cluttered appearance must be avoided._

   **R: I think the biggest problem currently is the table view on the mobile
   version. Due to the large amount of information, the table is not displayed
   correctly/ feels cramped. Maybe we can limit the mobile view to three
   columns. The selection column, a designated mobile column, and the actions
   column when needed.**

   I will give a quick overview per page of the mobile column layout:

   | Screen    | Designated Mobile Column    |
   | --------- | --------------------------- |
   | Media     | Preview, Name, Type, Status |
   | Campaign  | Name, Status                |
   | Approval  | Name, Approve, Deny         |
   | Locations | Name, Status                |
   | Billing   | Name, Date, Status          |
   | Users     | Name, Email, Role           |

2. _Pop-ups and duplication: Ensure that pop-ups and other elements are duplicated across all pages to avoid additional work in the future._

   **R: Can you duplicate the educational dashboard pop-up to all other tabs as well. Now I see the content is hardcoded. Can you use two slots. (title and content) and fill them in per tab.**

   Below is a list of all the content per tab:

   | Screen     | Title                               | Content                                                                                                    |
   | ---------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------- |
   | Dashboard  | Stay in Control with your Dashboard | Here you can see all your campaigns, statistics, and more.                                                 |
   | Media      | Your Media Library                  | You can upload images and videos here. Images must be in PNG or JPEG format. Videos must be in MP4 format. |
   | Campaign   | Create or Mange your Campaigns      | Here you can create a new campaign or manage your existing ones.                                           |
   | Approval   | Approval Process                    | Here you can approve or reject campaigns.                                                                  |
   | Billing    | Billing Information                 | This is a list of all your invoices.                                                                       |
   | Statistics | Your Campaign Statistics            | Here you can see all your campaign statistics.                                                             |
   | Settings   | Your Account Settings               | Here you can change your account settings.                                                                 |

3. _Moving buttons: Make buttons interactive and movable._
   **R: Sam wants a possible animation like animate.css "pulse". Would be handy to have as a boolean in the shared Button componente**

4. **Action button "three dots" modification: Change the "three dots" button in actions to a square button with the word "Actions" in black to make it clearer.**
   **R: The three dotted button in the actions column in the tables seems to be confusing. We can better have a button with the word actions in it. To prevent duplication of the word actions, I would like to leave the column name on the top blank. I will add a Figma design for this.**

5._Add language flag: Add a language flag at the top right corner so users can select their language._
**R: New addition. Users should be able to select their language. Can you add a language flag at the top right corner of the page? I will add a Figma design for this. For now a sample selection of English and Dutch is enough.**

6. _Campaign page design: Design the campaign page with two different backgrounds per information section (gray/white) to make all steps clear. Optionally add "Step 1," etc. Additionally, we want to display the preview with three different backgrounds to upgrade the design (e.g., a street background, shopping mall, or store)._
   **R: New addition. I will add a Figma design for this.**

7. _Add "Tips" and "FAQ" section: Add a section with information and questions about the account and advertising. Include information such as:_
   **R: This will be part of the documentation section. There will be sections like "Tips and FAQ" and "How to use the platform". Out of scope for now.**

8. _Missing media on the second page: Add the missing media section. Also, include a "preview" option on the campaign page so users can view an example._
   **R: Check what is meant by the second page. On the campaign page it might be nice to have a preview column with a preview button. The icon should be the eye icon. I will add a Figma design for this. This should open a popup with the preview component.**

9. _Payment page: Add a button to the "Billing" page so that customers can still upload/pay for their campaign. This is for customers who created a campaign but have not yet paid. Customers must pay immediately when placing an advertisement._
   **R: There is a Pay now button on the billing page.**

_Button: (Upload your advertisement). 10. Campaign preview: Show the campaign preview if a photo or video is added. The screen should automatically scroll down once media is added._
**R: The label "ADD YOUR MEDIA" should be changed to "Upload your advertisement". I will add a Figma design for this.**

11. _New team member registration: Add a page for new members signing up as team members at a company. For example, a structure page where the account owner can add a team member and assign statuses._
    **R: New Addition: I will make a quick invite page in Figma.**

12. _Approval pop-up: Add a pop-up for approving or rejecting an advertisement with an explanation for rejection and confirmation for approval (e.g., "Advertisement placed" or "Advertisement rejected"). Only show this when the customer logs in again or returns to the dashboard and an action has taken place._
    **R: I will add a Figma design for a rejected campaign. It will show a small icon with a dropdown which can hold the reason for rejection.**

13. _Payment status: Add status options "Paid" or "Upload your advertisement." As described earlier, “Unpaid” is unnecessary since customers always pay immediately or only see "Upload your advertisement" for incomplete campaigns._
    **R: The unpaid status is possible in the case of page abandonment (closing the page before finishing payment or letting the session expire). The unpaid status is a fallback for that scenario.**

14. _Terms and conditions agreement: Customers must agree to our terms and conditions via a pop-up when creating an account or campaign._
    **R: We should have a agree checkbos on the sign up page. I will add a Figma design for this.**

15. _Settings page: Add the ability to change email, password (with two-factor authentication), and language preferences. Also, include document privacy and cookie policy._
    **R: These items would come from the oAuth/ USer Management provider in this case Clerk.**

16. _Privacy and cookies agreement: Customers must agree to privacy and cookie terms during registration._
    **R: Same as 14.**

17. _"Add new location group" text: Change "Pay" to “Register your item” or “Register extra item.” Customers must be able to add a new bin without starting over since they have already purchased the bins. (The term "Pay" is not needed here.)_
    **R: Very true. THe label for that button should be changed to "Register your item". I will add a Figma design for this.**

18. _Media option: Add an extra button on the “Media (preview)” page with the text “Place advertisement” and a square border, allowing users to start a campaign directly from media._
    **R: I will add a Figma design for this.**

19. _Message option in Tips and FAQ section: Add an option for customers to send messages through a message layout with subject and message fields. These messages will be sent to the back-end and forwarded to our email for quick customer support._
    **R: This will take place in the Documentation section. Out of scope for now.**

20. _Drop-down fields: Simplify the input process by only displaying the next question after the customer has filled in the previous one. This will make the process less overwhelming. The screen should automatically scroll down to the next question option._
    **R: This changes the campaign into a wizard style interface. This has it's Pro's and Con's. I will change the Figma.**

21. _Logo on login page: Add our logo to the login page to fill up the empty space._
    **R: I will add a Figma design for this.**

22. _Login with phone number: Customers must be able to log in using their phone number (after confirming via email for the first time)._
    **R: This is a feature of the oAuth provider. Clerk has this feature.**

23. _Locations when creating a campaign: For the selected location overview:_

    _Add a border around each selected location._
    _Add options: "Selected" and "Remove." The "Selected" option should be the default, but customers must be able to quickly remove locations._

    **R: I will update the Figma design for this. It's just a quick way of telling what is selected and what is not.**

24. _Location management for "Purchase" customers: Add a map button to the location overview so customers can see all selected bin locations. Also, add this map to the campaign overview for customers who have already created a campaign._

25. _Email validation during registration: Show an example under the email address during sign-up. Customers must register with a business email address, e.g., contact@advertisegreen.com._
    **R: This is a feature of the oAuth provider. I will make an example of a unverified email address in Figma.**

26. _Additional dashboard statistics: Enhance the dashboard with two additional sections: "Start a new campaign" (link to the campaign page later) "Statistics" (link to the latest campaign statistics later) "Media" (link to the media page later)_

    **R: I will add a Figma design for this.**

27. _Status for Gold and VIP customers: Clearly display the customer account status. Customers can receive discounts based on their status:_

    - Silver (no discount at the start)
    - Gold (10% lifetime discount on advertisements after €25,000 spending)
    - VIP (15% lifetime discount on advertisements after €100,000 spending).

    **R: I will make a small badge for the user profile in Figma.**

28. _Bot protection: Implement Google reCAPTCHA or other security measures to protect against bots._
    **R: I will add a Figma design for this.**

29. _Minimum campaign duration: Set up a pop-up to indicate the minimum campaign duration._
    ** R: We currently cannot trigger a popup on static pages. I can make an example of a popup in Figma.**

30. _Moderator account: Create designs for a moderator account where ads can be approved or rejected. This should be separate from the normal back-end, such as WordPress._
    **R: Moderators can only moderate campaigns. So they will simply only have the dashboard and approval tab. I will add a Figma design for this.**

31. _Campaign page for custom bins: Create a separate campaign page for customers with their own bins_:

    _Customers must be able to select their own bin locations. They can see which bin is where through the bin registration, e.g., with a location title per bin._
    _The price must be removed here because customers with their own bins can place advertisements for free on their own bins._

    **R: Customers with their own bins can only select their own bins and do not have to pay to place an advertisement. I will add a Figma design for this.**

32. _Customers with their own bins:_
    _Customers with their own bins may still have the "Unpaid" option on the BILLING page. This is because they might have a monthly/annual license fee that failed to process._

    **R: True that's why it is essential to keep it there.**
