# Introduction and setup

This room focuses on the offensive security tool Gobuster, often used for reconnaissance. We will use this tool to enumerate web directories, subdomains, and virtual hosts.

For this room, we will use an Ubuntu 20.04 VM as a web server. This web server hosts multiple subdomains and vhosts. The web server also has two content management systems (CMS) installed - Wordpress and Joomla.

Throughout this room, we will be using a virtual machine where Gobuster is already installed, to enumerate the web server directories and subdomains. We work in a local network with a dnsmasq DNS server on the web server. To ensure we can resolve the domains used throughout this room, we need to change the /etc/resolv-dnsmasq file:

1. Open up a terminal on the the AttackBox and enter the command: sudo nano /etc/resolv-dnsmasq.
2. Insert nameserver 10.10.125.117 as the first line.
3. Save the file by pressing CTRL+O, followed by pressing ENTER, and then exit the editor by pressing CTRL+X.
4. Enter the command /etc/init.d/dnsmasq restart to restart the Dnsmasq service.
The file should look something like this:

<code>root@tryhackme:~# cat /etc/resolv-dnsmasq
nameserver 10.10.125.117
nameserver 169.254.169.253</code>

# Gobuster basic commands

Gobuster is an open-source offensive tool written in Golang. It enumerates web directories, DNS subdomains, vhosts, Amazon S3 buckets, and Google Cloud Storage by brute force, using specific wordlists and handling the incoming responses. Many security professionals use this tool for penetration testing, bug bounty hunting, and cyber security assessments. Looking at the phases of ethical hacking, Gobuster is placed between the reconnaissance and scanning phases. Gobuster utilises the following techniques:

**Enumeration**

Enumeration is the act of listing all the available resources, whether they are accessible or not. For example, Gobuster enumerates web directories.

**Brute Force**

Brute force is the act of trying every possibility until a match is found. It is like having ten keys and trying them all on a lock until one fits. Gobuster uses wordlists for this purpose. We can gather more information about usage with the `gobuster --help` command.

Let us look at an example of how we would use these commands and flags together to enumerate a web directory:

`gobuster dir -u "http://www.example.thm/" -w /usr/share/wordlists/dirb/small.txt -t 64`

* gobuster dir indicates that we will use the directory and file enumeration mode.
* -u "http://www.example.thm/" tells Gobuster that the target URL is http://example.thm/.
* -w /usr/share/wordlists/dirb/small.txt directs Gobuster to use the small.txt wordlist to brute force the web directories. Gobuster will use each entry in the wordlist to form a new URL and send a GET request to that URL. If the first entry of the wordlist were images, Gobuster would send a GET request to [http://example.thm/images/.](http://example.thm/images/)
* -t 64 sets the number of threads Gobuster will use to 64. This improves the performance drastically.

Now that we have a quick overview of Gobuster, let’s explore the different modes and their use cases in the following tasks.

