In this wiki section I will explain in details what `pyfet` can do and which are its commands. Please note that some of the commands can be upgraded, so only trust the source code 👍🏻 (I will try to keep this wiki updated as much I can). 

The project uses [typer](https://typer.tiangolo.com/), a nice cli library. Whenever you want, you can add `--help` to see the description of the command and its arguments. For more infos on the cli usage, please look at `pyfet --help`. 



# pyfet get

If you run `pyfet get` a looooot of stuff is going to happen:
1. pyfet starts to sniff the packets of your machines and stores the sessionkeys. It should work despite the browser type, but I just tested it with firefox.
2. pyfet ask you which type of login do you want to do
3. Once the login is done, it asks for a search query. The query must be made according to the login API, so look at [Gmail API](https://developers.google.com/gmail/api/guides) for google or [GraphAPI $filter](https://learn.microsoft.com/en-us/graph/filter-query-parameter?tabs=http) for microsoft. 
4. it downlaods the email found with the given query. 
5. it stops the traffic recording once done. 
6. it calculates the sha256, sha1 and md5 for each file generated and stores them in a json file with other useful information such as the download time and the save time (if I'm downloading a lot of emails they can differ a lot) 
7. then it asks for CIE PIN for signing the report. Most of the smartcard NFC reader should be supported, but it has been tested just on the **ACS ACR122U-A9** ([look here](https://mabe.altervista.org/ubuntu-22-04-installare-lettore-nfc-acr122u-nfc-tools/))
8. Once the report has been signed, it encrypts with **AES** the folder generated with the password you provide. 
9. During all the previous steps a `log_file` is generated and stored inside the folder

At the end you will have an encrypted zip. The zip will contain:
* a log file containing the output of the acquisition
* a json file containing some information about the acquisition and the hash of each file contained inside, except the `log_file`, signed in a p7m file. 
* a pcap file containing all the traffic sniffed (encrypted)
* a sslkeylog file containing the session keys recorded to decrypt the traffic
* the emails downloaded as raw bytes (so no encoding/decoding have been done during download)

# pyfet decrypt
When you run this command you can decrypt a zip file previously encrypted. Use `pyfet decrypt --help` to understand how to use it. 

# pyfet verify
This command can be launched inside the acquisition folder or on a file. If the given path is a folder, it searches for the report and it tries to verify the signature with the Italian CIE system and it extracts the orginal file. Because the CIE library doesn't store the original extension of the file, by default pyfet will save it as a json. **Warnging:** you can run verify offline but it will not verify if the cert has been revoked. 

# pyfet sign
This command permits to sign a document with the Italian CIE. Use `pyfet sign --help` to see how to use it. 

# pyfet check
This command checks the integrity of the acquisition folder by opening the report (json file) and by:
* calculating the sha256, sha1 and md5 for each file. Then it compares the sha with the ones in the report. 
* looking for missing files
* looking for extra files
* looking for malformations in the report itself

a possible successful output can be:

```
williamzeni@pop-os:~/Desktop/export-20241128140754$ pyfet check
                 ____     __ 
    ____  __  __/ __/__  / /_
   / __ \/ / / / /_/ _ \/ __/
  / /_/ / /_/ / __/  __/ /_  
 / .___/\__, /_/  \___/\__/  
/_/    /____/                

It checks the integrity of the folder
  folder path: /home/williamzeni/Desktop/export-20241128140754

LOG command check 2024-11-28 15:55:30.798172
Params:
  ->path: /home/williamzeni/Desktop/export-20241128140754



[-] Searching for report
[-] Loading data from report
[-] Recorded Pcap file: PASS
[-] Session keys file: PASS
[-] Analyzing emails
  -> loading  [####################################]  100%

[-] RECAP
  -> email missing: 0
  -> email not well formatted in report (positional reference): 0
  -> email tampered: 0
  -> email in folder but not in the report: 0


[-] RESULT: Verification successful

```

# pyfet scan
The scan is a command that performs a lot of integrity checks on the emails. A lot of different techniques are implemented in order to ensure the integrity of an email. 

WIP


 