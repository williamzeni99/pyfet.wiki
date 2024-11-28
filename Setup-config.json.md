After having followed al the steps of the [Installation](https://github.com/williamzeni99/pyfet/wiki/Installation), if you want to make the acquisition working with google or microsoft accounts, you need to setup the **config.json** file.

# Google Cloud (updated on 28/11/2024)
If you are not interested in acquiring gmail accounts please go to next section. 
For any reference, please look at the [guide](https://developers.google.com/workspace/guides/create-project) provided by google.

Here, I will list the steps I followed to make my project work:
1. Go to [https://console.cloud.google.com/](https://console.cloud.google.com/) and log in with your Gmail account
2. Click on the navbar **Select a project** and click on **New Project**
3. Write a project name (in my case `pyfet`), select the organization (in my case No organization) and then click **Create**
4. Once your project is created, please select it in the navbar
5. You will be prompt in the **Dashbord**, click on **Go to APIs overview** from the dashboard or on **APIs & Services** from the side menu
6. Enter in **OAuth consent screen**, select the option **External** and then click **Create** (with this step we will create a beta-project, in which just white listed users can use your app)
7. Now you are in the **Edit app registration**, please fill all the necessary entries and click on **Save and continue**
8. Don't setup any scope yet, we will do it in the next steps. Click on **Save and continue**
9. Add test users. Here you have to add the google accounts of the users you want acquire the emails from. You are limited to 100 users. When you are done please click on **Save and continue**
10. Enter in **Credentials**, click on **Create Credentials** and select **OAuth client ID**
11. Select **Desktop app** as application type, insert a name and then click **Create**. Now you have your `Google Credentials`. You don't need to save it right now as we will copy and paste in the `config.json` file. 
12. Enter in **Enabled APIs & services** and click on **Enable APIs & Services**
13. Search for **Gmail API** and click **Enable**

You are done! Please note that any time you want to acquire a new gmail account **you need to add it in the whitelist for test users**.
You can do it by entering your google cloud project, go to **APIs & services** > **OAuth consent screen** > **Add Users**. 
If you are not interested in microsoft accounts please skip the next section. 

# Set up config.js
Go to the pyfet installation folder (`pyfet_path`) and then go to `pyfet_path/pyfet`. There you will find a `config_example.json`. Copy and paste it in the same folder and rename it as `config.json`. Open it and copy and paste the needed `Google Credentials` and `Microsoft Credentials` in the json. The json field's names are the same of the ones you have in the credentials, please do not touch them. 

Set up completed! You are ready to user `pyfet` freely. 
If you want, you can have multiple config.json file as you can pass the path as argument in pyfet. More info in the User Guide