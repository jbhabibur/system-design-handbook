# Network Fundamentals: IP Address, Domain Name, and DNS

A simple guide explaining the core concepts of how devices find and communicate with each other on the internet.

---

## Visual Overview

![How IP Address, Domain Name, and DNS Work Together](images/dns-how-it-works.png)

> _This diagram illustrates how your browser queries the DNS server to translate a human-readable domain name into an IP address, allowing your device to connect with the target web server._

---

## 1. What is an IP Address?

- **Full Form:** Internet Protocol Address.
- **Definition:** A unique numerical address assigned to every device (like a computer, phone, or server) connected to the internet or a network.
- **Simple Example:** Just like a postal code or house address helps deliver mail to your exact home, an IP address helps send data from one device to another over the internet.
- **Format:** Made of numbers. For example, `192.168.1.1` (IPv4). Due to the growing internet, a newer version called IPv6 is also used, which looks like: `2001:db8::ff00:42:8329`.

---

## 2. What is a Domain Name?

- **Definition:** A text-based address used to visit websites on the internet.
- **Why it's needed:** Computers and servers only understand numbers (IP addresses). However, it is hard for humans to remember long or complex numbers. Domain names were created using alphabets to solve this problem.
- **Simple Example:** Names like `google.com`, `facebook.com`, or `wikipedia.org` are domain names. Instead of typing an IP address, we easily type these readable names into a browser to visit any website.

---

## 3. What is DNS?

- **Full Form:** Domain Name System.
- **What it does:** It works like a giant phone book for the internet. When you type a domain name into your browser (like `youtube.com`), your computer doesn't know its underlying IP address. DNS translates that domain name into the correct IP address so the website can load on your device.
- **Simple Analogy:** On your phone, you save a contact by a name (like "Rahim") and tap it to call, while your phone dials the actual 11-digit number behind the scenes. Similarly, DNS finds and connects the right IP address behind the name you type.

> If you have read the full topic, the first question in your mind will be: **'How will I find the server computer?'**
>
> As soon as we start giving the answer to this, concepts like **IP addresses**, **domain names**, and **DNS** come into play, which we will learn on the next chapter.
>
> 👉 **[Go to the next chapter by clicking the link](./networking-fundamentals/README.md)**
