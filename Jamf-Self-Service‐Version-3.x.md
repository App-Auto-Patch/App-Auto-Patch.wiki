To use App Auto-Patch 3.0 in a Self Service scenario, first follow the instructions on the Jamf Pro deployment page to install App Auto-Patch to the Mac. 

Then you just simply need to create a Jamf Pro policy including the Files and Processes payload and add the following command: `sudo appautopatch --workflow-install-now`

![](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/9705cd262ed0f3134c629dbf18b0ff2d305f7f42/Images/AAP-JamfPro-SelfServiceExample.png)


Then configure the `Self Service` tab with your preferred settings. Feel free to take this example to populate your description field within Self Service for your Mac users: 

```
# **App Auto-Patch: Simplifying Your Mac Experience**

## **Introduction:**
App Auto-Patch is a groundbreaking tool designed to make your life easier by automating the update and patch process for the applications on your Mac. This user-friendly app combines smart technology and intuitive prompts to keep your software up-to-date effortlessly.

## **Why You'll Love App Auto-Patch:**

### *Hassle-Free Updates:* 
Forget about the tedious task of manually checking and updating your applications. App Auto-Patch does it all for you.
### *Simple and User-Friendly:* 
With its integration of swiftDialog prompts, the app provides a straightforward and engaging user interface, making application management a breeze.
### *Stay Up-to-Date Effortlessly:* 
The app takes care of identifying and applying the latest patches to your software, ensuring you're always working with the most current and secure versions.

## **Key Features:**
### *Automatic Application Discovery:* 
App Auto-Patch instantly identifies all the applications installed on your Mac and manages updates for you.
### *Seamless Integration:* 
Built on a robust platform, this app works quietly in the background, keeping your software updated without disrupting your workflow.
### *Enhanced Security:* 
By ensuring your applications are always up-to-date, App Auto-Patch enhances the security of your device, protecting you from vulnerabilities that outdated software can pose.

## **Conclusion:**
App Auto-Patch is more than just a tool; it's your personal assistant for maintaining the applications on your Mac. It’s designed to give you peace of mind, knowing that your software is always current and secure, letting you focus on what you do best. Experience the convenience of automated updates and enjoy a smoother, more secure computing experience.
```

![AAP-SelfService](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/6b861866ad7233267312b9c25f7ff06bd5304741/Images/AAP-JamfPro-SelfServiceDescription.png)