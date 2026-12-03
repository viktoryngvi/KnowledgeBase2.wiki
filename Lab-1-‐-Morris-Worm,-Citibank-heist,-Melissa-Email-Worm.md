
Investigate the following cybersecurity cases and
analyze:
1 The attack vector / methodology
2 The impact of the incident
3 The vulnerabilities exploited


Morris Worm (1988)
Link: https://www.fbi.gov/news/stories/morris-worm-30-years-since-first-major-attack-on-internet-110218
1.	The worm spread widely because it had multiple attack vectors, such as only targeted computers that had a specific Unix OS version, exploited a weakness in the Sendmail program and a bug in the “finger” program, AKA Buffer Overflow, that identified network users and password guessing. It was also designed to stay hidden.


2.	An estimated 6.000 computers, the entire internet at the time, out of approximately 60.000 connected to the Internet were infected, grinding them to a halt. It also spread into number of colleges and public and private research centers that made up the early national electronic network. MIT, Harvard and NASA were among those affected. Vital military and university functions slowed to a crawl. Emails were delayed for days.


3.	Specific weaknesses in Unix that contained vulnerabilities services and configurations the worm exploited. A weakness in the email program’s debugging function allowed the worm to execute commands remotely.  The “finger” weakness was a buffer overflow caused by unsafe gets() function. And weak or easily guessed passwords allowed the worm to access additional user accounts.


Citibank heist (1994)
Link: https://www.fbi.gov/news/stories/a-byte-out-of-history-10-million-hack
1.	The institution’s cash management system was attacked, which allowed corporate clients to move funds from their own accounts into other banks around the world.

2.	 Approximately 40 illegal transfers were made from late June through October, mostly going into oversea bank accounts and ultimately adding up to more than 10 million dollars.

3.	They gained access by exploiting the telecommunications network and compromised valid user IDs and passwords.



Melissa Email Worm (1999)
Link: https://en.wikipedia.org/wiki/Melissa_(computer_virus)
1.	David L. Smith used a stolen AOL account to post an infected Microsoft Word document to the Internal newsgroup alt.sex, with the accompanying message it contained passwords for adult-content websites. Opening the document activated the virus and computers using Microsoft Outlook it sent copies of itself to the first 50 entries in the user’s address book. The resulting email appeared to come from someone the recipient knew. Subject line started with “Important message from” followed by sender’s name. Its body was written “Here is that document you asked for, don’t show anyone else 😉”, with the attachment file list.doc. 

2.	Infected computers interrupted email services at several organizations. Microsoft suspended outgoing mail for about 5 hours and Intel reported that it had been affected. Melissa worm did not normally delete files, but organizations incurred substantial costs when email systems were disrupted and infected computers had to be cleaned. The spread was largely contained within several days but removing it from affecting systems took longer. The FBI estimated total cost of cleanup and repairs at 80 Million dollars. 

3.	Melissa was a macro virus carried in a Word document. When the attachment was opened in Word 97 or Word 2000, its macro code copied the infected document into Word’s default template and lowered the program’s macro-security settings. Documents subsequently opened or created in Word could then become infected. 
