---
layout: post
title: "Tricks for Scraping Every Record from Korea's National Law Information Center"
category: done
lang: en
ref: lawcenter-guide
---

### Background
- Building a DB of court case data and legislation data from Korea's National Law Information Center.
- Full content download is not supported. Only list download is available (title + ID), so you have to either visit each page individually or use the OPENAPI.
- Direct page URLs:
  - Court cases: `https://www.law.go.kr//LSW//precInfoP.do?precSeq={ID}`
  - Legislation: `https://www.law.go.kr//LSW//lsInfoP.do?lsiSeq={ID}&chrClsCd=010202&urlMode=lsInfoP&efYd={8-digit enforcement date}&ancYnChk=0`
- If you have an OPENAPI account, you can retrieve records one by one as XML:
  - Court cases: `http://www.law.go.kr/DRF/lawService.do?OC={email_id}&target=prec&ID={ID}&type=XML`
  - Constitutional Court decisions: `http://www.law.go.kr/DRF/lawService.do?OC={email_id}&target=detc&ID={ID}&type=XML`
  - Administrative appeals: `http://www.law.go.kr/DRF/lawService.do?OC={email_id}&target=decc&ID={ID}&type=XML`
  - Legal interpretations: `http://www.law.go.kr/DRF/lawService.do?OC={email_id}&target=expc&ID={ID}&type=XML`
  - Legislation: `http://www.law.go.kr/DRF/lawService.do?OC={email_id}&target=law&ID={ID}&type=XML`

### Problem
- The list download at https://open.law.go.kr/LSO/lab/lawListSupport.do only provides 40,000 records at a time — whether HTML, Excel, or XML. It looks like it gave you everything, but the sequence number stops at 40,000.
- Total records: 85,660 court cases, 149,712 legislation items. What about the rest?

### Goal
- Use date range search to split the dataset into chunks that each fit within the 40,000 limit.

### Solution

Legislation counts by date range:
- 1950.01.01~1970.12.31: 15,640
- 1971.01.01~1980.12.31: 10,502
- 1981.01.01~1990.12.31: 10,060
- 1991.01.01~2000.12.31: 17,815
- 2001.01.01~2010.12.31: 32,827
- 2011.01.01~2015.12.31: 22,881
- 2016.01.01~2023.06.29: 33,998
- 2023.06.30~2060.06.30: 550 (upcoming legislation)
- Total: ~143,723 (older colonial-era laws were excluded)

Court case counts by date range:
- 1940.01.01~1980.12.31: 13,191
- 1981.01.01~2005.12.31: 39,981
- 2006.01.01~2023.06.29: 32,487
- Total: 85,659

Additional categories (each fit in a single download):
- Constitutional Court decisions: 29,924
- Legal interpretations: 7,284
- Administrative appeals: 25,515

Process:
- Scraped each HTML list page to extract IDs, then merged them into a single txt file.
- Fetched each XML record individually, parsed it, and stored the data in MariaDB.
- Used Python's `ThreadPoolExecutor` for parallel processing since page fetch times can vary.
