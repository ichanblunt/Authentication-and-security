# Authentication-and-security

Requiring two factor authentication (Entra Admin Center):

Reason- It's important that tenants have secure account access. Authentication will limit threat-actors from accessing the organizations' information.  

The first step is to find the conditional access tab to create a new policy. 
<img width="1572" height="900" alt="Screenshot 2026-12-20 130040" src="https://github.com/user-attachments/assets/cf1e5fc5-c318-4b93-9205-273c68a5b706" />

It's Important to make sure that break glass accounts and Entra sync accounts are excluded from any access policies. Break glass accounts are emergency accounts which can be used when all other admin accounts have been locked out. The directory sync service should be excluded as well as it is very important for account synchronization between the cloud and Active Directory, in hybrid environments. Including it could interfere with its processes.  
<img width="812" height="812" alt="Screenshot 2026-12-20 131155" src="https://github.com/user-attachments/assets/23b29ec5-2581-4fcc-87f6-608ab5a299a3" />

Another configuration setting to change is “grant access”. Which needs to allow access once multifactor authentication has been completed.
<img width="1537" height="827" alt="Screenshot 2026-12-20 130342" src="https://github.com/user-attachments/assets/1b85058f-074f-48cb-9673-649e9b3a741a" />

Since this is a new policy, it's important that we choose to report only first. This will help with testing the policy before implementation. 
<img width="452" height="82" alt="Screenshot 2026-12-02 144900" src="https://github.com/user-attachments/assets/94ad9cb5-b59d-4e1a-a328-e7ae8c88e6cd" />

Log analysis-  
When Jaden logs in without authentication, the logs report the sign in. The multifactor policy is reported so we know that the logs triggered an account access, which did not require multifactor authentication.<img width="1242" height="42" alt="Screenshot 2026-12-08 090900" src="https://github.com/user-attachments/assets/7fdc8f5f-045e-43ab-8007-6e6e5d7a634e" />
<img width="800" height="421" alt="Screenshot 2026-12-08 091039" src="https://github.com/user-attachments/assets/e6edf289-caa9-443e-b5fa-01e03345b24d" />

Now I'll turn the policy on rather than having it report only (by editing the policy), and Jaden is then required to authenticate himself. 
<img width="148" height="320" alt="IMG_6163 (1)" src="https://github.com/user-attachments/assets/01ce7069-51b5-4aa3-a076-bbd023e39e5f" />
<img width="808" height="37" alt="Screenshot 2026-12-08 093455" src="https://github.com/user-attachments/assets/cdc6fefa-8bed-4219-b1dd-2f310b636db5" />






