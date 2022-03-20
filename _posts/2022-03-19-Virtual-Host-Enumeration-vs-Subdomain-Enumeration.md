## Virtual Host Enumeration vs Subdomain Enumeration
---

I've been working through a lot of web enumeration material recently, including content discovery and subdomain enumeration. One question I kept coming back to was why `ffuf -H "Host: FUZZ.target.htb"` finds sites that DNS brute forcing never does. Both techniques produce results that look identical, such as `dev.target.htb`, so I initially assumed they were the same thing.

They aren't. Each technique answers a different question, and understanding that difference made many boxes much easier to approach. This post explains both, using a small lab to demonstrate the difference.


### Two Separate Questions
---

When you type `http://dev.target.htb` into your browser, two separate things happen:

1. **DNS:** Your computer asks "what IP address belongs to `dev.target.htb`?"
2. **HTTP:** Your browser connects to that IP and requests the website called `dev.target.htb`.

**Subdomain enumeration** attacks question 1. You query DNS with a wordlist and see which names resolve to an IP.

**Virtual host (vhost) enumeration** attacks question 2. You already know the IP, so you connect directly to it and ask for a list of different site names to see which ones the server actually responds to.

The important part is that a web server can be configured to serve a site that has **no DNS record anywhere**. In CTFs this is almost always the case since there's no public DNS for `.htb` names, but it is also common in real environments with development and staging sites.


### Background: The Host Header
---

A little history helps here. In the HTTP/1.0 era, one IP address generally meant one website. As IPv4 addresses became scarce, hosting many sites on a single IP became necessary, so HTTP/1.1 made the `Host` header mandatory. Every request now states which site it wants:

```
> GET / HTTP/1.1
> Host: admin.target.htb
```

The web server (Apache, nginx, IIS, and so on) reads that header and selects which site configuration should answer the request. Each of those site configs is called a **virtual host** in Apache or a **server block** in nginx. If nothing matches, the server falls back to a default site.

Here's what that looks like in nginx:

```nginx
server {
    listen 80;
    server_name target.htb;
    root /var/www/main;
}

server {
    listen 80;
    server_name dev.target.htb;
    root /var/www/dev;
}
```

Same IP, same port, two different websites. The **only** thing that decides which one you get is the `Host` header in the request, and the client controls that header.


### Building a Small Lab
---

To demonstrate this without a full target machine, I wrote a small Python web server that behaves like nginx with three vhosts. It looks at the `Host` header and serves a different page depending on what you ask for. Anything it doesn't recognize gets the default page.

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

SITES = {
    "target.htb": b"<h1>Welcome to Target Corp</h1><p>Nothing to see here.</p>\n",
    "dev.target.htb": b"<h1>Dev Portal</h1><p>TODO: remove debug login before launch</p>\n",
    "admin.target.htb": b"<h1>Admin Login</h1><form>user/pass</form>\n",
}
DEFAULT = SITES["target.htb"]


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        host = self.headers.get("Host", "").split(":")[0].lower()
        body = SITES.get(host, DEFAULT)
        self.send_response(200)
        self.send_header("Content-Type", "text/html")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):
        pass


HTTPServer(("127.0.0.1", 8080), Handler).serve_forever()
```

A normal request returns the default site:

```
$ curl -s http://127.0.0.1:8080/
<h1>Welcome to Target Corp</h1><p>Nothing to see here.</p>
```

Changing the `Host` header returns a different site:

```
$ curl -s -H 'Host: dev.target.htb' http://127.0.0.1:8080/
<h1>Dev Portal</h1><p>TODO: remove debug login before launch</p>
```

DNS, however, has no record of this name:

```
$ getent hosts dev.target.htb || echo "(no result)"
(no result)
```

The site exists and the server will serve it to anyone who requests it by name, but no DNS-based tool will ever find it.


### Why DNS Brute Forcing Misses It
---

Tools like `gobuster dns`, `dnsrecon`, `amass`, and sites like crt.sh all ask some version of "does a DNS record or certificate exist for this name?" If an administrator set up a development site and only added it to their own `/etc/hosts` file (a common practice), there's nothing for those tools to find.

That doesn't make subdomain enumeration less useful. It finds things vhost fuzzing can't, such as subdomains that point to entirely **different** servers. Both techniques belong in a methodology. Here is how they compare:

| | Subdomain Enumeration | Vhost Enumeration |
|---|---|---|
| Question | Does DNS know about this name? | Does this web server answer differently for this name? |
| Talks to | DNS servers (or passive sources) | The web server directly |
| Finds | Names with DNS records, even on other IPs | Sites on **this** server, even with no DNS |
| Tools | gobuster dns, dnsrecon, amass, crt.sh | ffuf with a Host header, gobuster vhost |


### Fuzzing the Host Header with ffuf
---

A first attempt without any filtering looks like this:

```
$ ffuf -u http://127.0.0.1:8080/ -H 'Host: FUZZ.target.htb' -w words.txt
staging                 [Status: 200, Size: 59, Words: 7, Lines: 2, Duration: 0ms]
internal                [Status: 200, Size: 59, Words: 7, Lines: 2, Duration: 0ms]
mail                    [Status: 200, Size: 59, Words: 7, Lines: 2, Duration: 0ms]
api                     [Status: 200, Size: 59, Words: 7, Lines: 2, Duration: 0ms]
...
```

Every word appears to be a hit. This is caused by the default site. The server returns a `200 OK` with the default page for any name it doesn't recognize, so the status code alone tells us nothing.

The useful signal is the **Size** column. Almost every response is 59 bytes, which is the default page, so we can filter that size out with `-fs`:

```
$ ffuf -u http://127.0.0.1:8080/ -H 'Host: FUZZ.target.htb' -w words.txt -fs 59
admin                   [Status: 200, Size: 43, Words: 2, Lines: 2, Duration: 0ms]
dev                     [Status: 200, Size: 65, Words: 7, Lines: 2, Duration: 1ms]
```

Both hidden vhosts are now visible. Alternatively, `-ac` (auto-calibrate) sends a few random names first, learns what the default response looks like, and filters it automatically:

```
$ ffuf -u http://127.0.0.1:8080/ -H 'Host: FUZZ.target.htb' -w words.txt -ac
dev                     [Status: 200, Size: 65, Words: 7, Lines: 2, Duration: 0ms]
admin                   [Status: 200, Size: 43, Words: 2, Lines: 2, Duration: 0ms]
```

On real targets the default response isn't always a 200. It may be a `301` redirect to the main domain, or a `404`. The approach is the same: identify the default response and filter it with one of these options:

- `-fs` filter by size in bytes
- `-fw` filter by word count (useful when the page reflects the hostname and the size varies slightly)
- `-fl` filter by line count
- `-fc` filter by status code

For wordlists, SecLists has `Discovery/DNS/subdomains-top1million-5000.txt` which is a solid starting point.


### Accessing a Discovered Vhost
---

Your browser still can't resolve `dev.target.htb`, so you need to map it to the target IP. The usual approach is adding an entry to `/etc/hosts`:

```
$ echo "10.10.11.120 target.htb dev.target.htb admin.target.htb" | sudo tee -a /etc/hosts
```

For a quick check without editing the hosts file, curl's `--resolve` option tells it to use a specific IP for a given hostname:

```
$ curl -s --resolve dev.target.htb:8080:127.0.0.1 http://dev.target.htb:8080/
<h1>Dev Portal</h1><p>TODO: remove debug login before launch</p>
```

This is more accurate than setting the `Host` header alone, because the URL, the `Host` header, and (for HTTPS) the TLS hostname all match, exactly as a real browser would send them.


### Additional Considerations
---

- **Check the certificate on HTTPS sites.** The Subject Alternative Names in a certificate often list other vhosts directly.

```
$ openssl s_client -connect target.htb:443 </dev/null 2>/dev/null | openssl x509 -noout -text | grep DNS:
```

- **The default site can be the interesting one.** Browse to the raw IP or send an invalid `Host` header. The fallback site is sometimes an old, forgotten application.
- **Vhosts are per port.** A server might have one set of vhosts on 80 and an entirely different set on 8080 or 443. Fuzz each web port separately.
- **Add the base domain first.** If the site redirects you to `target.htb`, add that to `/etc/hosts` before you start fuzzing. Otherwise you are only measuring the redirect.


### Summary
---

- DNS answers "where is this site?" The `Host` header answers "which site on this server do I want?"
- A server can host sites that have no DNS record at all, and subdomain tools will never see them.
- Vhost fuzzing means connecting to the IP and cycling the `Host` header with something like `ffuf -H "Host: FUZZ.target.htb"`.
- Expect a catch-all default site, so filter by size, words, lines, or status (or use `-ac`).
- Run both subdomain and vhost enumeration. They find different things.
