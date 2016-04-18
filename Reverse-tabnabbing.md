# Tabnabbing

## What is tabnabbing ?

Internet phishing has taken it to a whole new level, tabnabbing is a trick that hijacks and switches browser page tabs in order to easily phish people and steal their credentials. This puts a powerful new weapon in the hands of identity thieves.

## Difference between tabnabbing and reverse tabnabbing

To perform regular tabnabbing, you'll need to find an XSS vulnerability in the website where you want to perform the tabnab, or you could put the script in your own website and try to trick people visiting your website.

Reverse tabnabbing on the other hand, does not require an XSS vulnerability but is way sneakier than the regular tabnab. Even though they both are very effective. The downside of reverse tabnabbing is that it can be fully mitigated, but a lot of security experts seem not to care, which the hackers feast on.

# Putting theory into practice

I will only be discussing reverse tabnabbing as this was requested. (Google, Facebook and LinkedIn were/are prone to this).

In order to perform this attack, the following elements are required/could come in handy :

1. Your own website, preferably hosted on a VPS, as free hosting services will detect your 'malicious' code.
2. Social Engineering Toolkit (SET), standard on Linux Kali, this makes it easy to scrape (copy), website login pages.







