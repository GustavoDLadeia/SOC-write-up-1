## Write-up THM - Benign

### Scenario

One of the client's IDS generated an alert indicating the execution of a potentially suspicious process. The investigation revealed that one of the hosts in the Human Resources department showed signs of compromise. During the analysis, the execution of tools related to network information gathering and scheduled task creation was observed, reinforcing the compromise hypothesis.

### Network Structure Information

**IT Department**

* James
* Moin
* Katrina

**Human Resources Department**

* Haroon
* Chris
* Diana

**Marketing Department**

* Bell
* Amelia
* Deepak

---

#### Answer 1

A mapping of the alerts generated during the analyzed period was performed, totaling **13,959 activities**.

<img src="images/w-up1.png" width="400">

---

#### Answer 2

The use of a **homograph attack** technique was identified, aiming to impersonate a legitimate user. By analyzing rare events and the usernames present in the logs, the user **Amel1a** was identified attempting to impersonate the legitimate user **Amelia**, who belongs to the Marketing department.

---

#### Answer 3

Using searches on the **Username** and **schtask** fields, it was possible to analyze the activity of each user. During the investigation, it was identified that the user **Chris** executed a scheduled task, indicating behavior consistent with a system update routine.

---

#### Answer 4

To identify a possible use of **LOLBins** for payload downloads, rare events in the **command_line** field were analyzed. The investigation revealed that the user **Haroon** downloaded the malicious executable.

<img src="images/w-up.png" width="500">

---

#### Answer 5

To bypass security mechanisms, the **LOLBin certutil.exe** was used to establish an external connection and download the payload. Since **certutil.exe** is a Microsoft-signed binary and is included by default in Windows, its execution may go unnoticed by traditional security solutions.

---

#### Answer 6

Based on the last relevant log of the investigation, it was possible to conclude that the host was compromised on **2022-03-04**.

---

#### Answer 7

The domain used to download the payload was:

**`controlc.com`**

---

#### Answer 8

The payload installed on the compromised machine was:

**Benign.exe**

---

#### Answer 9

By analyzing the C2 server and accessing the URL **`https://controlc.com/e4d11035`**, it was possible to locate the malicious flag:

**THM{KJ&*H^B0}**

---

#### Answer 10

The URL accessed by the compromised host was:

**`https://controlc.com/e4d11035`**

The same URL used to retrieve the flag from the previous answer.

## Conclusion

The room is straightforward, and although the website estimates an average completion time of 150 minutes, 30 minutes are more than enough to complete it. The exercises are simple, and there is no need to build complex queries, making it suitable even for beginners in SIEM who want to practice without facing significant difficulty.
