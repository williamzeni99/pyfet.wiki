In this wiki section I will explain in detail what `pyfet` can do and which are its commands. Please note that some of the commands can be upgraded, so only trust the source code 👍🏻 (I will try to keep this wiki updated as much I can). 

The project uses [typer](https://typer.tiangolo.com/), a nice cli library. Whenever you want, you can add `--help` to see the description of the command and its arguments. For more infos on the cli usage, please look at `pyfet --help`. 

**DISCLAIMER**: Pyfet is designed to follow the best practices about digital evidence collection and digital evidence analysis. However, it is the responsibility of the user to ensure that the tool is used in compliance with local laws and regulations. This tool must be used as a support tool by forensic experts. Always look at the source code and please open an issue if you see something wrong. 

If you want to add new login methods or functionalities in general, please refers to the [Developers Guide](https://github.com/williamzeni99/pyfet/wiki/ForDevelopers)

# pyfet get

If you run `pyfet get` a looooot of stuff is going to happen:
1. pyfet starts to sniff the packets of your machines (with [scapy](https://scapy.net/)) and stores the sessionkeys (with [libsslkeylog](https://github.com/leo9800/libsslkeylogfile)). It should work despite the browser type, but I just tested it with firefox.
2. pyfet ask you which type of login do you want to do
3. Once the login is done, it asks for a search query. The query must be made according to the login API, so look at [Gmail API](https://developers.google.com/gmail/api/guides) for google or [GraphAPI $filter](https://learn.microsoft.com/en-us/graph/filter-query-parameter?tabs=http) for microsoft. 
4. it downlaods the email found with the given query. 
5. it stops the traffic recording once done. 
6. it calculates the sha256, sha1 and md5 for each file generated and stores them in a json file with other useful information such as the download time and the save time (if I'm downloading a lot of emails they can differ a lot) 
7. then it asks for CIE PIN for signing the report. Most of the smartcard NFC reader should be supported, but it has been tested just on the **ACS ACR122U-A9** ([look here](https://mabe.altervista.org/ubuntu-22-04-installare-lettore-nfc-acr122u-nfc-tools/))
8. Once the report has been signed, it encrypts the folder generated with the password you provide using **AES** algorithm ([pyzipper](https://pypi.org/project/pyzipper/)). 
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
This command can be launched inside the acquisition folder or on a file. If the given path is a folder, it searches for the report and it tries to verify the signature with the Italian CIE system ([CIE-middleware-linux](https://github.com/italia/cie-middleware-linux)) or with a general PEM certificate and it extracts the orginal file. Because the CIE library doesn't store the original extension of the file, by default pyfet will save it as a json. The same behavior is reproduced for the PEM certificate. **Warnging:** you can run verify offline but it will not verify if the cert has been revoked. If a certificate it is self-signed it will prompt a warning message. 

# pyfet sign
This command permits to sign a document with the Italian CIE or with a generic PEM privatekey and PEM certificate. Use `pyfet sign --help` to see how to use it. From a forensic perspective, please notice that during acquisition signing in a second moment (and not with the command `get`) can be considered a violation of the chain of custody. An user could eventually modify the report before signing it. 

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

# pyfet extract
This command extracts all the attachments for a given email. If the path is a folder, it will search for all emails in the folder and it will extract the attachments for each one in a new dedicated directory. If the folder name looks like export-xxxxxx, it will search for directory 'emails' inside. 

# pyfet scan
The command scan performs a lot of integrity checks on the emails. A lot of different techniques are implemented in order to ensure the integrity of an email. All the checks can be found in `pyfet_installatin_path/pyfet/scanner/checks`

## SPF check
SPF ([Sender Policy Framework](https://it.wikipedia.org/wiki/Sender_Policy_Framework)) is a standard used for verifying that the IP of the sender is white-listed (allowed to send the email). Because all the headers can be spoofed, as shown in the Black Hat 2020 by Jianjun Chen, Vern Paxson and Jian Jiang (I leave their tool [here](https://github.com/chenjj/espoofer)), making a real verification under a forensic perspective is very hard. 
This tool checks just the last SPF (eventually can be attached multiple SPFs but the last one should be the most relevant one) and performs the following controls:
1. it checks if the SPF header is present among the email headers
2. it validates the SPF header with a regular grammar (RFC7208 with additional IP-v6 support)
3. it checks the SPF result included in the header (remember, it can be spoofed)
4. starting from the top, it validates the Received headers (RFC5322) and it checks if the IP contained in the SPF header is also contained in one of the Received (if I'm the sender my public IP should be present in the Received, but notice this can be not true if a Proxy is used)
5. if the SPF header is missing, it tries to rescue the email and the domain from the Return-Path header (it validates the header with RFC5321)
6. if the SPF header is missing, it tries to rescue the public IP from the list of Receiveds. It searches for the first Received that contains the domain found in the Return-Path and extract its IP if present. 
7. Finally, using an IP address, a domain, and an email, it verifies the SPF record against the current DNS entry. **Warning**: This is not considered digital evidence, as SPF records can change over time. Therefore, passing or failing this check does not provide additional forensic insights. This check is retained to allow the forensic expert, who may have a deeper understanding of their particular case, to decide whether or not to use it. Proceed with caution.

To ensure the validity of the SPF, you need access to the SPF record (retrieved from DNS) as it existed at the time the email was sent. The forensic expert can potentially obtain this information by inspecting DNS server logs or subscribing to a reliable DNS History service (although I attempted to integrate some into the tool, their limitations proved too restrictive). The same challenge applies to DKIM; however, additional significant considerations can be made in that case. 


## DKIM check
DKIM ([DomainKeys Identified Mail](https://it.wikipedia.org/wiki/DomainKeys_Identified_Mail)) is a protocol that applies a digital signature to selected parts of an email. The public key for checking the signature is available in a DNS record, which selector is included in the DKIM email header. 
Validating a DKIM is pretty simple thanks to the library [dkimpy](https://pypi.org/project/dkimpy/) but this process has some limitation. In detail, the following checks are made:
1. It checks if DKIM headers are present (yes, they can be more than one, as the email service can modify the email, we will se it better in the ARC-CHAIN check)
2. It validates the DKIMs with regular grammar (RFC8616). To be honest, dkimpy applies different parsing schemes to validate the header and to craft its objects, so my grammar seems to be an extra check. Why leaving it? Because I'm not sure which type of parsing is performed on the tag values, as I didn't inspect the library so deeply. For instance: if a tag expects an email, does it parse a general string or does it create an email object? Honestly, I might have been too superficial in this case, but both checks (the one with my logic and the one performed by dkimpy) are executed, and in my testing, I haven’t found any scenarios where one passes and the other fails.
3. It performs DKIM validation using dkimpy. The optional `x` tag can lead to validation errors from a forensic perspective, so the library’s behavior is modified in this context. The `x` tag specifies the expiration date of the signature, providing an extra layer of security when included by the sender or SMTP server. However, because dkimpy validates signatures at the time of the call, most DKIM signatures with the `x` tag fail validation. To address this, I perform an additional check and override the `dkimpy.validate_signature_fields()` function with a custom implementation. Specifically, it retrieves the sending time by inspecting the Received headers (not the Date header, as that is controlled by the sender) and determines whether the `x` tag was valid at the time of sending. If the `x` tag was valid, the function is overridden to ignore it and proceed with dkimpy verification. If not, the tool reports that the DKIM signature was invalid at the time of sending.

**Warning**: Also in this case, DNS remains a crucial factor since the DKIM record might have changed but, unlike SPF, other considerations can be made. For instance, a DNS History service cannot effectively track changes to DKIM records because their structure includes `selector._domainkey.domain.com`, where the `selector` is a custom value. Without knowledge of all the custom selectors, it is impossible to retrieve the public key if a selector is changed. However, differently from SPF, it is uncommon to change the key frequently and, considering how digital signatures work, if the DKIM check passes, the probability that its public key changed is zero (if the algorithm is collision resistant of course 😜 ). So, the following guidelines are suggested:
* If the DKIM check is **PASS**, you are sure that the components signed have not been altered during the transmission of the message
* if the DKIM check is **NOT PASS**, you cannot conclude anything. The selector could have been changed as the public key as well. In addition, some email clients voluntary break DKIM signatures by modifying the body of the email. I will explain it better in ARC CHAIN check paragraph. 

## DMARC check
DMARC ([Domain-based Message Authentication, Reporting & Conformance](https://it.wikipedia.org/wiki/DMARC)) is an email authentication protocol designed to protect email senders and recipients from phishing, spoofing, and other forms of email fraud. DMARC builds on existing authentication protocols, SPF (Sender Policy Framework) and DKIM (DomainKeys Identified Mail), to provide a policy framework for handling messages that fail authentication and a mechanism for reporting on email activity. From a forensic perspective, it doesn't add any significant information. So, this tool does the following checks:
1. It checks if the Authenticaion-Results headers are present. 
2. It validates each one by using a regular grammar (RFC8601)
3. It inspect the results provided in the headers (please look if there is a discrepancy between the results provided by DKIM check and SPF check and the results found in the header)


## ARC CHAIN check
ARC ([Authenticated Received Chain](https://en.wikipedia.org/wiki/Authenticated_Received_Chain)) is a protocol designed to improve email authentication and enhance the reliability of email forwarding systems. It helps preserve the results of SPF and DKIM validation even when an email passes through multiple intermediaries (such as email forwarding services or mailing lists) by signing the email at each hop, creating a "chain" of trust.

This tool utilizes dkimpy to handle ARC validation but includes an additional log under specific conditions. As noted in the [Microsoft community](https://learn.microsoft.com/en-us/archive/blogs/tzink/why-does-my-email-from-facebook-that-i-forward-from-my-outlook-com-account-get-rejected) (see also this [related article](https://wordtothewise.com/2016/12/dkim-canonicalization-or-why-microsoft-breaks-your-mail/)), Microsoft often disrupts DKIM signatures because it modifies the email body.

A common example of such modifications is the addition of tags like [EXTERNAL] in the subject line of emails sent from external domains to an organization. While this feature is helpful for identifying external emails, it inadvertently breaks the DKIM signature by altering the email's content. Unfortunately, there is no way to prevent or undo these changes once the email is modified.

The tool assumes that if the ARC chain is valid up until the last hop, and the email fails ARC only after arriving at a Microsoft account, this is expected behavior. In such cases:
* A Warning is raised to indicate that the ARC failure is likely due to Microsoft's alterations, not a forgery or other malicious activity.
* This helps the forensic expert understand that the broken DKIM signature at the final hop is normal in this context.

This approach ensures transparency while accommodating the known behaviors of email services like Microsoft that unintentionally disrupt email authentication protocols.

As for DKIM check, the DNS records used for validating the ARC chain are not the correct ones, because we should have the ones used during the server validation process. However, the guidelines used for DKIM are still valid also for the ARC chain.  


## ATTACHMENTS DATE check
Attachments provide valuable information about the nature of an email, and Pyfet attempts to extract useful metadata, focusing on the `Modify Date`. This refers not to the filesystem's last edit date, which is lost once an email is sent, but to the internal metadata embedded within files like PDFs or images, indicating when they were last modified. Pyfet uses Exiftool to identify the `Modify Date`, and if this timestamp is later than the email's receiving time, it suggests the attachment has been altered. While this issue cannot arise when Pyfet directly acquires emails from the server, as it preserves the original metadata, it may occur if Pyfet is run on a manually acquired mailbox. In such cases, this discrepancy could indicate that the victim's machine is compromised, potentially by a virus or other malicious activity.

As always, the time of sending is retrieved from the Received headers.


## VIRUSTOTAL check
Additionally to the date check, the `sha256` of the attachment payload is computed and it is verified with [Virustotal](https://www.virustotal.com) service. VirusTotal is an online service that aggregates antivirus engines, URL scanners, and other tools to analyze files, URLs, domains, and IP addresses for malicious content. It provides a centralized platform for detecting and identifying malware, phishing sites, and other cybersecurity threats. VirusTotal is widely used by individuals, cybersecurity researchers, and organizations to assess the safety of files and online resources.

Pyfet signals if the attachments are considered malicious.

## HOMOGRAPHIC check
[IDN homograph attack](https://en.wikipedia.org/wiki/IDN_homograph_attack) is a common type of attack in phishing scenarios. Pyfet simply controls the `From Header` and verifies if it doesn't contain latin characters.   

## RETURNPATH check
A simple way to check if an email has been spoofed is to check if the Return-Path domain matches the From domain. If it doesn't, the possible scenarios are: the email has been spoofed or the email has been sent from a proxy. Using a proxy is common when you use services [MailChimp](https://mailchimp.com/) so be sure to further investigate if the domains don´t match.  

## IPGEOLOCATION check
This is not a real check. Basically it provides some information about the sender ip using the  [IpGeolocation](https://ipgeolocation.io/ip-location-api.html) api. To retrieve the sender ip, it searches for the first public ip found in the Received header, starting from the bottom. Notice that the header can be spoofed and the is no way to actually verify it. 

## Output example for scan

```
[-] Scan started
  [-] email: 54e9641751f1223ef7b0742bd4941863479e6a75a7e231e357b4c81cfb5dfff1.eml 
      -> spf present: True
      -> spf well formatted: True
      -> spf result: pass
      -> found sender-ip in spf record: 209.85.220.73
      -> found spf-ip in received header: True
      -> return path is present: True
      -> return-path is well formatted: True
      -> tested spf now (this is not a digital evidence)
        [209.85.220.73][3vdwDZwgTD8Qxy-1ozv8kmmy4x32.qyyqvo.myw3o236svvskw9oxsqwksv.myw@gaia.bounces.google.com]: pass, sender SPF authorized
      -> dkims present: True
      -> dkim-0 is well formatted: True
      -> dkim-0 tags well formatted: True
      -> dkim-0 is passed: True with date 1728306366
      -> dmarcs present: True
      -> dmarc-0 is well formatted: True
      -> dmarc-0 is passed: True
      -> dmarc-0 dkim tag: pass
      -> dmarc-0 spf tag: pass
      -> arc-chain validation result: pass, success
      -> attachments date check: No attachments found, skipped
      -> virustotal check: No attachments found, skipped
      -> homographic attack check: PASSED
      -> returnpath check: PASS - Domains match
      -> ip geolocation check: Sender IP 50.31.156.113 is located in Chicago, United States, isp - AC PM LLC


  [-] email: 35f7d60b2f6b592724a4a36870b6554bea6f77d47ecb80956bcdb4afa2d246b7.eml 
      -> spf present: True
      -> spf well formatted: True
      -> spf result: none
      -> found sender-ip in spf record: 209.85.220.69
     ....

```



 

 