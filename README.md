# The Portfolio That Gets You Hired in 2027

**Research Paper No. 18**
**Adjimon Kouatonou, MBA, Mercy University, Dobbs Ferry, New York, USA**

DOI: https://doi.org/10.5281/zenodo.25422382

Google Colab notebook: https://colab.research.google.com/drive/1QwbqHSRKhthnD0iyhHQkx_hFWnrJY-eF

All my research: https://kadjimonn-cell.github.io/

ORCID: https://orcid.org/0009-0005-5500-4919

## Why I built this

I kept seeing cybersecurity portfolios that were hard to judge. A screenshot of a tool, a certificate, and a note saying the project worked. I spent enough time working tickets and findings to know that a screenshot tells you the software opened. It does not tell you much about the person who opened it.

Students kept asking what to build, and the answers were usually lists. I have read those lists during my own job search, and afterward I still had to decide what to sit down and build. So I did the work in the other order. Three small projects, public data, one notebook that runs for free, and I counted the misses next to the successes.

I want to be careful with the title. Students ask the question that way, so I kept it. Inside the paper, nothing I built guarantees anyone a job in 2027 or any other year. A job opening has a budget behind it, a location, sometimes a clearance. Most of that is outside what a student controls. The portfolio is one of the few parts that is not.

## What I found

**Email.** The UCI Spambase data, 4,601 real emails. On a test set of 1,151 emails, my keyword rule caught 361 of 454 spam messages and flagged 102 good emails. Logistic regression caught 401 and flagged 30. My random forest caught 416 of 454, flagged 16 good emails, and still missed 38 spam messages. If I were a student showing this in an interview, I would talk about those 38. That is where the thinking is.

**Network alerts.** A seeded sample of 100,655 records from KDD Cup 1999, with 25,164 in the test set. A threshold rule caught 2 of 18 rare attacks. Logistic regression caught 10. The forest caught 14 of 18, and 838 of 844 test attacks in all, with no false alarms. Please read the limits before you celebrate that score. The data is old and simulated. In a real operations center, with encrypted traffic and cloud services changing under you, I do not expect anything like it. When a score comes back almost perfect, my first question now is whether the test was too easy.

**Vulnerabilities.** This one is closest to my paid work, findings and POA&M tracking and records in eMASS. I took 1,861 entries from the CISA Known Exploited Vulnerabilities catalog, 366 of them marked as known ransomware use, with EPSS scores for December 18, 2026. 1,853 entries matched a score. Only 4 of the 200 newest entries were known ransomware entries, against 95 of the 200 with the highest EPSS scores. Federal due dates still apply either way. I know a date on a POA&M is not a suggestion. My point is smaller. The order you work a queue in is a decision, so count what the order does.

## Limits, in my own words

The email data came from Hewlett-Packard in 1999. It is a personalized sample, not everybody's inbox, and spam has changed a lot since then. The network data is simulated and from 1999 too, so I do not read those scores as what would happen in a real security operations center. The vulnerability counts are a snapshot. CISA adds entries and EPSS scores move, so if you run the notebook later with fresh data, your numbers will differ from mine, and that is expected. I also did not test whether any portfolio gets a person hired. I have no hiring data, and I won't pretend I do.

## Files

- `Research_Paper_18_The_Portfolio_That_Gets_You_Hired_in_2027.ipynb`: the notebook. Run it from the beginning.
- `results.json`: the results file behind the numbers in the paper.
- The full paper PDF is on Zenodo: https://doi.org/10.5281/zenodo.25422382

## Check my numbers

Open the Colab notebook above and run all the cells. The first numbers to check are 1,151 test emails with 416 spam messages caught by the forest, 25,164 test network records with 838 attacks caught, and 1,861 CISA entries with 366 known ransomware entries. Don't trust my numbers. Run them.

If you are a student, finish one small thing that another person can check. That is the whole lesson.

Keywords: cybersecurity portfolio, email triage, alert triage, vulnerability prioritization, reproducible research, workforce development, cybersecurity, artificial intelligence

Adjimon Kouatonou, MBA
