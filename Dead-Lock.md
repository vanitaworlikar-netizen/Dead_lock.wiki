**After setting the Oracle environment using oraenv and logging into SQL*Plus as SYSDBA, we create two database users.**

<img width="849" height="497" alt="image" src="https://github.com/user-attachments/assets/2e832832-33e1-4d53-b027-c84253271215" />

<img width="805" height="154" alt="image" src="https://github.com/user-attachments/assets/83059230-80c6-40a1-80ad-f849645e7f5c" />

***
**After attempting to connect with user VANITA and encountering the ORA-01045 error due to missing CREATE SESSION privilege, we logged in as SYSDBA and granted the required privilege to enable successful user login.**

<img width="888" height="162" alt="image" src="https://github.com/user-attachments/assets/a5576b8a-a4f1-4f7a-a573-71477ec9f190" />

***
**After granting CREATE SESSION, CREATE TABLE, and CREATE VIEW privileges to user VANITA, the user was able to successfully connect to the Oracle database.**

<img width="806" height="129" alt="image" src="https://github.com/user-attachments/assets/fc372556-0bc4-4728-a50a-e5985b54e420" />

***
**After logging in successfully, the EMP table was created and some sample data was added to use for further practice.**

<img width="817" height="371" alt="image" src="https://github.com/user-attachments/assets/4fc847b1-922d-4ede-b182-3728b9e30dee" />

***

**After inserting the records, the changes were saved using COMMIT, and the data was verified by selecting all records from the EMP table.**

<img width="830" height="222" alt="image" src="https://github.com/user-attachments/assets/f39ce806-9974-40d4-93eb-2377f22c5a76" />

***
**After logging in as SYSDBA, INSERT and UPDATE permissions on VANITA.EMP were successfully granted to user SAGAR.**

<img width="823" height="128" alt="image" src="https://github.com/user-attachments/assets/d01abf4b-8ff2-49e0-abad-b5be9d761387" />

***
**After this step, open a new terminal to continue.**

***
**Again, the Oracle environment was set using oraenv and login was done as SYSDBA in SQL*Plus. When trying to connect as user SAGAR, the login failed with ORA-01045 due to missing CREATE SESSION privilege, so the connection was denied, and then re-login was done as SYSDBA to regain administrative access.**

<img width="819" height="456" alt="image" src="https://github.com/user-attachments/assets/6993bd79-6e91-4a79-a1dc-891982bb7f2d" />

***
**After granting CREATE SESSION and CREATE VIEW privileges to user SAGAR, the login was successful, but selecting data from VANITA.EMP failed with ORA-01031 due to insufficient privileges.**

<img width="827" height="225" alt="image" src="https://github.com/user-attachments/assets/2910ba91-b44f-4d31-8ff9-fe4c4436a251" />

***

**Logged in to the database as SYSDBA with full access.**

<img width="828" height="46" alt="image" src="https://github.com/user-attachments/assets/7c9ea467-44a8-4644-be4f-b41aaf16bf03" />

***
**After granting INSERT, UPDATE, and SELECT privileges on VANITA.EMP to SAGAR, the user was able to successfully connect and access the table.**

<img width="863" height="234" alt="image" src="https://github.com/user-attachments/assets/693d67bf-8a68-4f43-887a-afaf23c00fc4" />

***
**In this SQL operation, the employee salaries were updated using the UPDATE command, and the changes were permanently saved in the table using the COMMIT statement**

<img width="833" height="352" alt="image" src="https://github.com/user-attachments/assets/8282ace9-5d16-4dc8-a23c-bbc3ac57f9da" />

<img width="826" height="352" alt="image" src="https://github.com/user-attachments/assets/ba3c2301-86ac-4843-a384-ac8a6397923d" />

***
**After completing the above steps, we go back to the first terminal window to continue the next operations.**

***

**During the execution of update operations on the emp table, a deadlock error (ORA-00060) occurred, which was resolved by committing the previous transaction and re-executing the update successfully**

<img width="821" height="399" alt="image" src="https://github.com/user-attachments/assets/efeddcb0-1857-4f31-a6e7-a92a3d1d1f37" />

***
**In this session, the salary of employee ID 102 was updated successfully and committed, but an attempt to access the ‘vanita’ table failed with ORA-00942 (table or view does not exist), and then data was correctly retrieved from the emp table.**

<img width="840" height="454" alt="image" src="https://github.com/user-attachments/assets/85159257-78a2-4927-9aa5-9967d146800b" />
