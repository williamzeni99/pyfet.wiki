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
```


 