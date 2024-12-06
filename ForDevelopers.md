The Developer guide is made to describe in detail which was the idea behind Pyfet and explain how to properly use the many interfaces to build new login methods, signature systems and email checks. 

# History and scope
**Pyfet** was born as part of my computer engineering thesis at the Politecnico di Milano. Under the guidance of my advisor, Prof. Stefano Zanero, I had the opportunity to develop my thesis in collaboration with Secure Network, a leading cybersecurity company. I chose to focus on the field of Digital Forensics, a challenging and highly specialized area of study.

My work was supervised by Marcello Pogliani, my company mentor, who suggested creating a forensic tool for email analysis. Over the first few weeks, I delved into his past case studies, explored various ISO standards, and reviewed academic papers on the topic. It quickly became clear to me that forensic research is a complex and multifaceted domain.

As I began exploring existing open-source tools for email acquisition and analysis, I noticed significant gaps. Most tools lacked an optimal, fully open-source, and free system for managing and signing evidence during acquisition. The analysis of email headers, a critical component in forensic investigations, was often limited and superficial. Moreover, I found that these tools rarely provided guidance for their users. While it’s true that such tools are primarily aimed at highly skilled professionals, I believe the responsibility to prevent misuse or misinterpretation of results lies with the tool itself.

This realization led to the development of **Pyfet**, a support tool designed primarily for Italian forensic experts but adaptable to the broader forensic community. Pyfet’s goal is to assist forensic technicians in both the acquisition and analysis phases of email investigations. As described in the previous sections, the tool already supports a range of services. At its core, however, it was built with a modular architecture to allow for the seamless addition of new features, ensuring its flexibility and scalability for future enhancements. 


# Structure of the project
Pyfet is a command-line interface (CLI) tool built using [**Typer**](https://typer.tiangolo.com/), a powerful Python library for creating intuitive and user-friendly CLI applications. Typer handles most of the parameter input logic, making the interface accessible and easy to navigate. Each CLI command is implemented in a dedicated `commands.py` file, ensuring the tool remains well-organized and scalable.  

Within Pyfet, functionality is divided into several **packages**, each responsible for a specific feature of the tool. This modular architecture allows for clarity, maintainability, and the seamless integration of new capabilities.  

The current packages are as follows:  

- **`headerparser`**: Verifies compliance with various RFC standards using regular grammars.  
- **`oauth`**: Manages all authentication systems for email acquisition.  
- **`scanner`**: Conducts email scans by applying multiple forensic checks.  
- **`signer`**: Handles the management of supported digital signatures.  
- **`sniffer`**: Manages network traffic acquisition and session key handling.  
- **`utils`**: Provides general-purpose methods and utilities for the project.  
- **`config`**: Manages the tool's configuration file (`config.json`).  

This architecture not only supports the current features but also provides a robust foundation for future enhancements, ensuring that Pyfet can evolve alongside the needs of the forensic community.

# How to implement a new signature method
A new signer method can be added by implementing the abstract class `Signer` and `Certificate`. Please, add a new package in `signer` (like `ARUBASigner`) and add inside all the necessary files. Then, implement all the methods of Signer and Certificate (something like class `ARUBASigner` and `ARUBACertificate`) being sure to follow the guidelines provided in the source code itself. Please, add a significant name to the `config.json` under **'sign_methods'** (like **'ARUBA'** ). Finally, add the name in the if condition of the method `instanceSignerFromMethod(sign_method:str)-> Signer:` in `utils > generics.py` as described
```
def instanceSignerFromMethod(sign_method:str)-> Signer:
    if sign_method=="CIE":
        return CIESigner()
    
    if sign_method=="PEM":
        return PEMSigner()
   
    # added here the new method 
    if sign_method=="ARUBA":
        return ARUBASigner()  
 
    raise Exception(f"programming error: {sign_method} not present")
```

Now you are ready to use another signature method!

# Add a new OAuth method
To add a new OAuth you need to implement the abstract class `Auth`. Please add a new file in `oauth` (like `aruba_oauth.py`) and implement all the methods of the abstract class:
* use the method `__init__()` to include all the necessary initial data for the authentication.
* use `login()` to authenticate your user. Here the class should save something like credentials or auth_tokens. Please raise an Exception if anything goes wrong.
* use `getMe()` to retrieve the user information. You have at least to return the user email but you can return also a string with other useful information such as Name Surname etc.. Please be sure to enable the encryption feature during acquisition to avoid sensitive data leaks.
* use `search_emails()` to retrieve the emails. You can use a query for searching. How implementing the query is left to the developer, it is kindly suggested to use the default search criteria of the chosen api. Please do not save the emails yet, as they will be saved later. Be sure to not parse in any way the emails, retrieve always bytes-like data. 

After having develop your class, you need few more steps. Configure `config.json` to add the login method:

```
{   
    "logins":{
        "google":{
            "client_id":"SECRET", 
            "client_secret":"SECRET", 
            "server_port":8000
        }, 
        "microsoft":{
            "client_id":"SECRET"
        },
        /*my new login method*/
        "aruba":{
            "aruba_data_x":"SECRET", 
            "aruba_data_y":"SECRET", 
            "aruba_data_z":8000,
            ...
        }, 
    }, 
...
```
The data inserted here must be kept secret and should be used by the command `__init__()` in creating your `Auth` (for instance `__init__(aruba_data_x, aruba_data_y, aruba_data_z)`. Then you have to properly add the authentication method to the function `def getAuth_from_domain(domain:str, config:Config)-> Tuple[Auth, str]` in `utils/mail.py`
```
def getAuth_from_domain(domain:str, config:Config)-> Tuple[Auth, str]:

    domain_data = config.get_login(domain)

    if domain=="google":
        google=domain_data
        client_id=google["client_id"] #stuff like this can raise exceptions, please take care of it
        client_secret=google["client_secret"]
        port=google["server_port"]

        if client_id=="":
            return None, "you forget to configure client_id in the configuration file"
        if client_secret=="":
            return None, "you forget to configure client_secret in the configuration file"
        if port=="":
            return None, "you forget to configure port in the configuration file"

        return GoogleOAuth(client_id=client_id, client_secret=client_secret, port=port), None
    
    ...
   

    # Adding my new login method
    if domain=="aruba":
        aruba=domain_data
        aruba_value_x = ...
        aruba_value_y = ...
        ...

        if aruba_value_x =="" or aruba_value_x not accettable:
            return None, "you forget to configure aruba_value_x in the configuration file"

        if aruba_value_y =="" or aruba_value_y not accettable:
            return None, "you forget to configure aruba_value_y in the configuration file"
        ....
        

        return ArubaOAuth(aruba_value_x, aruba_value_y, ...), None
    
    return None, "domain not implemented yet"

```

# How to add a new check for the email 
All the checks used are included in `scanner/checks`. To create a new one, please use the `Check` abstract class and implement the method inside.The class name should by something like: **NEWCHECK_check**. A Check has one `FET` email associated, that is the one to verify. If you have additional attributes to add, such as api keys, please add them to the `config.json` file, and add the attributes to **__init__()**. The method `do_check()` must return a boolean and a list of logs. Please look at other checks to understand how it should work. 

Once you have created you class, please append the check to the method `scan()` in `scanner.py`
```

def scan(self, config:Config)->Tuple[bool, List[str]]:
        from pyfet.scanner.checks.check_interface import Check
        from pyfet.scanner.checks.dkim_check import DKIM_check
        from pyfet.scanner.checks.spf_check import SPF_check
        from pyfet.scanner.checks.arc_chain_check import ARC_CHAIN_check
        from pyfet.scanner.checks.attachments_date_check import ATTACHMENTS_DATE_check
        from pyfet.scanner.checks.virustotal_check import VIRUSTOTAL_check
        from pyfet.scanner.checks.dmarc_check import DMARC_check

        # Import the new check
        from pyfet.scanner.checks.mynew_check import NEWCHECK_check        

        todos_check:list[Check]=[]
        todos_check.append(SPF_check(fet=self))
        todos_check.append(DKIM_check(fet=self))
        todos_check.append(DMARC_check(fet=self))
        todos_check.append(ARC_CHAIN_check(fet=self))
        todos_check.append(ATTACHMENTS_DATE_check(fet=self))
        todos_check.append(VIRUSTOTAL_check(fet=self, api_key=config.get_api_key("virustotal")))
        
        # MY New check
        todos_check.append(NEWCHECK_check(fet=self, data_x=config.get_data_x(), data_x=config.get_data_y() ... ))

        
```

Now the check will be done with the others one. 


# Extras on config.json
If you want to add extra data in the `config.json` file, please remember to add additional methods in class `Config` in `config/config.py`, and use just the Config object in the project. For instance:

config.json
```
      ...
        "microsoft":{
            "client_id":"SECRET"
        }
    }, 
    "api_keys":{
        "virustotal": "SECRET"
    },
    "sign_methods":[
        "CIE",
        "PEM"
    ],

   "my_new_stuff":{
        ...
   }
}
```

Config class
```

class Config:

    def __init__(self, filepath:Path):
        self.filepath = filepath
        with open(filepath, 'r') as file:
            self.data = json.load(file)


    def get_login_domains(self)->list[str]:
        if "logins" not in self.data:
            raise Exception("config.js is malformed. Look at the wiki for more info")        
        return list(self.data.get('logins', {}).keys())
    
    def get_login(self, key:str)->object:
        if "logins" not in self.data:
            raise Exception("config.js is malformed. Look at the wiki for more info")
        
        data = self.data["logins"]
        if key not in data:
            raise Exception(f"{key} is missing in logins list")
        
        return data[key]

    ...
    # my new stuff methods
    def get_my_new_stuff(self, additional_attributes)->what_to_return:
       if something is not fine:
          raise Execepiton("this key is not fine")

       return what_to_return

    def get_my_new_stuff_2(self, additional_attributes)->what_to_return:
       if something is not fine:
          raise Execepiton("this key is not fine")

       return what_to_return
```


 