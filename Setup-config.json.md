After having followed al the steps of the [Installation](https://github.com/williamzeni99/pyfet/wiki/Installation), if you want to make the acquisition working with google or microsoft accounts, you need to setup the **config.json** file. Notice that you can acquire a mail box also with IMAP, but most of the email providers are starting to not support it anymore. 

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

# Microsoft Entra ID (updated on 28/11/2024)
Setting up a Microsoft Entra ID Free account have been a pain in the ass because I didn't want to leave them my credit card number. Feel free to follow any other online guide to create a working Entra ID project. Just be sure to enable the graph api for emails. 

Now I will list what I have done to get a totally FREE account (with limitations of course) and setup the project
1. Create a microsoft account with outlook you don't already have one. 
2. Go to [Azure](https://azure.microsoft.com), press **Get started with Azure** and then **Try Azure for free**
3. You should be prompt to the login interface, please login with the account you have just created
4. Now there will be a page asking for your personal data, please fill all the required fields and then click **Next**. 
5. Ok, now they will ask your bank account information. NOPE, I will not fall for it. Do me a rimjob first. Close the tab. 
6. Enter [Entra Admin Center](https://entra.microsoft.com) and login with your email. WE ARE IN!
7. In the side menu, click **Applications** > **App registrations** and then **New registration**
8. Write the name of the app (`pyfet` in my case), select **Accounts in any organizational directory and personal Microsoft accounts** in the supported account types and leave blank the URI section. Then click **Register**.
9. Now you will be prompted in your app. Enter in **Authentication** and press **Add a platform**
10. Select **Mobile and desktop applications** and in custom redirects add `http://localhost`, click **Configure**, then press **Add URI** and add  `http://127.0.0.1` and `https://127.0.0.1`. When you have done, press **Save** at the end of the page.
11. Go to **API permissions** and click **Add a permission**. Click on **Microsoft Graph** > **Delegated permissions** and the under **OpenId** permissions tick _email_ and _profile_, under **Mail** thick _Mail.Read_. When you have done it, press **Add permissions** at the end of the page. 

You are done! You can find the `Microsoft Credentials` (you will need just the application client ID) in your application page. Set up config.json to end the configuration. **Attention!** The authentication will work as long as you are a free microsoft account (ie outlook, hotmail). If you want to acquire a business account you need your **Tenant (Directory ID)** to be inserted in the allowed applications of the business.


# Set up config.js
Go to the pyfet installation folder (`pyfet_path`) and then go to `pyfet_path/pyfet/config`. There you will find a `config_example.json`. Copy and paste it in the same folder and rename it as `config.json`. Open it and copy and paste the needed `Google Credentials` and `Microsoft Credentials` in the json. The names of the JSON fields match those in the credentials. Please do not modify them. You can modify the port number for google, if you know there is already another service using it.
As you can see, in the `config.json` you will find also `api_keys`. In this section you can add and setup the service you want to use between the supported one. Each of this api can be used for acquisition or analysis purposes. Please check the source code under `pyfet_path/pyfet/scanner/checks` to see when they are used and how. For more details on the config.json fields, please look at the [Developers Guide](https://github.com/williamzeni99/pyfet/wiki/ForDevelopers)

Set up completed! You are ready to user `pyfet` freely. 
If you want, you can have multiple config.json file as you can pass the path as argument in pyfet. More info in the [User Guide](https://github.com/williamzeni99/pyfet/wiki/UserGuide)