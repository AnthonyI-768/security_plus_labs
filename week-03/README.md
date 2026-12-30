# Week 3: Threat Actors and Vulnerabilities

* Attacked DVWA (run in Docker on Ubuntu, offline of seclab) from kali with SQL injection and XSS, then compared Low vs Medium security to see which defenses worked
* Traced the header of a spam email. SPF, DKIM and DMARK all passed, so it was a false positive, not phishing
* Brushed up on: threat actors and their motives, phishing/smishing/vishing, typosquatting, watering holes, supply chain attacks, SQLi, XSS, buffer overflows, race conditions, zero-days

### DVWA: SQL injection and XSS

**SQL injection**
* Typed 1' OR '1'='1, then 1' UNION SELECT user, password FROM user#
* Result: all users were shown, then usernames with their MD5 password hashes
* What a defender would see  in logs: quotes , OR '1'='1, UNION SELCT in the id parameter
* Fix: parameterized queries (way of writing command so what is written can only be treated as data) (escaping quotes on Medium helped but isnt enough)

**XSS (reflected)**
*Typed: <script>alert('XSS')</script>, then <img src=x onerror=alert(1) on Medium 
* Result: A pop up ran on Low. Medium stripped <script> but the <img> trick still ran
* What a defender would see in logs: <script>, onerror=
* Fix: Input validation and output encoding

### Traced a spam email's header
* Pulled the full header (Show original) and checked SPF, DKIM, DMARC, the Received lines and From vs Return-Path
* The message ID was showing that it came from Kalshi's Customer.io sending server. All the checks passed
