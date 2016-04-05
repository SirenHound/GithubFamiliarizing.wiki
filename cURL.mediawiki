{{hatnote|Not to be confused with [[Curl (programming language)|Curl]], a programming language with a similar name.}}
{{Other uses|Curl (disambiguation)}}
{{lowercase title}}
{{one source|date=November 2010}}
{{Infobox software
| released             = {{Start date and age|1997}}<ref name=history>[http://curl.haxx.se/docs/history.html cURL History Page]</ref>
| name                 = cURL
| logo                 = 
| screenshot           = [[File:Screenshot of cURL command line interface.png|373px]]
| caption              = Example output from <code>curl -O</code>
| author               = Daniel Stenberg<ref name=17yearhistory>{{cite web |url=http://daniel.haxx.se/blog/2015/03/20/curl-17-years-old-today/ |title=curl, 17 years old today |last1=Stenberg |first1=Daniel |date=20 March 2015 |website=daniel.haxx.se |publisher= |access-date=20 March 2015}}</ref>
| developer            = [http://curl.haxx.se/docs/thanks.html Contributors to the cURL project]
| status               = Active
| frequently updated   = yes
| operating system     = [[Cross-platform]]
| programming language = [[C programming language|C]]
| genre                = [[FTP client]] / [[HTTP client]]
| license              = Free Software: [http://curl.haxx.se/docs/copyright.html MIT/X derivate license]
| website              = {{url|http://curl.haxx.se/}}
}}

'''cURL''' (/kɝl/ or /kə:l/<ref>[http://curl.haxx.se/docs/faq.html cURL - Frequently Asked Questions]</ref>) is a computer software project providing a [[library (computing)|library]] and [[command-line]] tool for transferring data using various [[Protocol (computing)|protocols]]. The cURL project produces two products, '''libcurl''' and '''cURL'''. It was first released in 1997. The name originally stood for "see URL".

== libcurl ==
libcurl is a free client-side URL transfer [[Library (computing)|library]], supporting [[FTP]], [[FTPS]], [[Gopher (protocol)|Gopher]], [[HTTP]], [[HTTPS]], [[Secure copy|SCP]], [[SSH File Transfer Protocol|SFTP]], [[Trivial File Transfer Protocol|TFTP]], [[Telnet]], [[DICT]], the [[file URI scheme]], [[LDAP]], LDAPS, [[IMAP]], [[POP3]], [[SMTP]] and [[RTSP]]. The library supports HTTPS certificates, [[HTTP POST]], [[HTTP PUT]], FTP uploading, [[Kerberos (protocol)|Kerberos]], HTTP form-based upload, proxies, [[cookie (web)|cookie]]s, user-plus-password authentication, file transfer resume, and [[HTTP proxy]] tunneling.

The libcurl library is portable. It builds and works identically on many platforms, including [[Solaris (operating system)|Solaris]], [[NetBSD]], [[FreeBSD]], [[OpenBSD]], [[Darwin (operating system)|Darwin]], [[HP-UX]], [[IRIX]], [[AIX]], [[Tru64]], [[Linux]], [[UnixWare]], [[HURD]], [[Windows]], [[Symbian]], [[AmigaOS]], [[OS/2]], [[BeOS]], [[OS X]], [[iOS]], [[Android (operating system)|Android]], [[Ultrix]], [[QNX Neutrino]], [[BlackBerry Tablet OS]] and [[BlackBerry 10]],<ref>[http://blackberry.github.com/ndk/components.html Open Source Components for the Native SDK for BlackBerry Tablet OS]</ref> [[OpenVMS]], [[RISC OS]], [[NetWare]] and [[DOS]].

The libcurl library is free, [[thread-safe]] and [[IPv6]] compatible. [[language binding|Bindings]] are available for more than 40 [[computer languages|languages]], including [[C (programming language)|C]]/[[C++]], [[Java (programming language)|Java]], [[PHP]] and [[Python (programming language)|Python]].

The libcurl library can support [[Transport Layer Security|SSL/TLS]] through [[OpenSSL]], [[GnuTLS]], [[Network Security Services|NSS]], [[wolfSSL]], [[mbed TLS]], [http://axtls.sourceforge.net/ axTLS], [[QSOSSL]] on [[IBM i]], [[Secure Transport]] on OS X and iOS, and [[Security Support Provider Interface|SChannel]] on Windows.

== curl ==
A command line tool for getting or sending files using [[URL]] syntax.

Since cURL uses libcurl, it supports a range of common Internet protocols, currently including HTTP, HTTPS, FTP, FTPS, SCP, SFTP, TFTP, LDAP, DAP, DICT, TELNET, FILE, IMAP, POP3, SMTP and RTSP (the last four only in versions newer than 7.20.0 or 9 February 2010).

cURL supports [[HTTPS]] and performs SSL certificate verification by default when a secure protocol is specified such as HTTPS.  When cURL connects to a remote server via HTTPS, it will first obtain the remote server certificate and check against its [[CA certificate]] store the validity of the remote server to ensure the remote server is the one it claims to be.  Some cURL packages have bundled with CA certificate store file.  There are few options to specify CA certificate such as—cacert and—capath.  --cacert option can be used to specify the location of the CA certificate store file.  In the Windows platform, if a CA certificate file is not specified, cURL will look for a ca certificate file name “curl-ca-bundle.crt” in the following order:
* Directory where the cURL program is located
* Current working directory
* Windows system directory
* Windows directory
* Directories specified in the %PATH% environment variables<ref>[https://curl.haxx.se/docs/sslcerts.html cURL - Protocol docs - SSL Certificate Verification]</ref>

cURL will return an error message if the remote server is using a self-signed certificate, or if the remote server certificate is not signed by a CA listed in the CA cert file.  -k or—insecure option can be used to skip certificate verification.  Alternatively, if the remote server is trusted, the remote server certificate CA can be added to the CA certificate store file.

== Examples of cURL use from command line ==
Basic use of cURL involves simply typing curl at the command line, followed by the URL of the output to retrieve.

To retrieve the [[example.com]] homepage, type:
 curl www.example.com

cURL defaults to displaying the output it retrieves to the standard output specified on the system (usually the terminal window).  So running the command above would, on most systems, display the www.example.com source-code in the terminal window.

cURL can write the output it retrieves to a file with the -o flag, thus:
 curl -o example.html www.example.com

This will store the source code for www.example.com into a file named example.html.  While retrieving output, cURL will display a progress bar showing how much of the output has downloaded.  Note however that cURL does not show a progress bar when preparing to display the output in the terminal window, since a progress bar is likely to interfere with the display of the output.

To download output to a file that has the same name as on the system it originates from, use the -O flag, for example:
 curl -O www.example.com/example.html

If the server responds that the file (example.html) is moved to a different location (indicated with a Location: header and a 3XX response code), use the -L flag, for example:
 curl -OL www.example.com/example.html

cURL can connect to a remote server via HTTPS protocol (return error message if a CA certificate file cannot be located)
 curl <nowiki>https://securesite.com/login.html</nowiki>

To specify a CA certificate file:
 curl—cacert c:\temp\cacerts.crt <nowiki>https://securesite.com/login.html</nowiki>

To skip certificate verification:
 curl—insecure <nowiki>https://self-signed-cert.com/login.html</nowiki>

Curl offers many other features such as proxy support, user authentication, FTP upload, HTTP post, SSL connections, cookies, file transfer resume, Metalink, as well as various other features.

== See also ==
{{Portal|Free software}}
* [[curl-loader]] - an open-source testing tool based on cURL
* [[libwww]]
* [[Wget]]
* [[Web crawler]]

==References==
{{reflist}}

==External links==
<!--==========================({{NoMoreLinks}})============================
    | PLEASE BE CAUTIOUS IN ADDING MORE LINKS TO THIS ARTICLE. WIKIPEDIA  |
    | IS NOT A COLLECTION OF LINKS NOR SHOULD IT BE USED FOR ADVERTISING. |
    |                                                                     |
    |           Excessive or inappropriate links WILL BE DELETED.         |
    | See [[Wikipedia:External links]] & [[Wikipedia:Spam]] for details.  |
    |                                                                     |
    | If there are already plentiful links, please propose additions or   |
    | replacements on this article's discussion page, or submit your link |
    | to the relevant category at the Open Directory Project (dmoz.org)   |
    | and link back to that category using the {{dmoz}} template.         |
    =========================({{NoMoreLinks}})=============================-->
*[http://curl.haxx.se/ cURL website]
*[http://curl.haxx.se/docs/manpage.html cURL manual]
*[http://curl.haxx.se/docs/comparison-table.html Comparison of cURL vs other open source download tools]
*[http://daniel.haxx.se/docs/curl-vs-wget.html Comparison of cURL vs wget]

{{Download managers}}

{{DEFAULTSORT:Curl}}
[[Category:Command-line software]]
[[Category:Free web crawlers]]
[[Category:Download managers]]
[[Category:Free FTP clients]]
[[Category:Hypertext Transfer Protocol clients]]
[[Category:Cross-platform free software]]
[[Category:Free software programmed in C]]
[[Category:C libraries]]
[[Category:1997 software]]
[[Category:Software using the MIT license]]
[[Category:Web scraping]]

