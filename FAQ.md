# FAQ

### How long does a scan take?

8-15 seconds for a fresh scan. Cached results return instantly. The variance depends on how fast the target domain responds to DNS, TLS, and HTTP probes.

### Why does the same domain show different scores on different days?

Scores reflect live infrastructure state. If a certificate gets renewed, a DNS record changes, or a security header gets added/removed, the score updates to reflect that.

### Do I need API keys to run it locally?

Only two probes require API keys: Performance (Google PageSpeed) and Safe Browsing (Google Safe Browsing). The other 9 probes work without any external credentials. If those keys are missing, those probes return null and the scoring adjusts weights accordingly.

### Can I scan any domain?

Yes, but with rate limits. The scanner only makes the same requests a browser or email server would — DNS lookups, TLS handshakes, HTTP requests, WHOIS queries. There's no port scanning or vulnerability testing.

### What's the confidence score?

The confidence score tells you how certain the engine is about a particular finding. If three independent probes (DNS, HTTP headers, ASN lookup) all say a domain uses Cloudflare, the confidence is ~0.97. If only HTTP headers indicate it, confidence drops to ~0.6 because headers can be spoofed. See [[Intelligence Engine]] for the full breakdown.

### How does domain claiming work?

You prove you own a domain by adding a DNS TXT record with a verification code. Once verified, the domain shows as "claimed" on your profile and you get bonus XP. The verification code is unique per user.

### Is the leaderboard global?

Yes. All users are ranked by total XP on a single leaderboard. The top 3 get the 3D chaos emerald treatment on the leaderboard page.

### Can I export my scan data?

Yes. The `/api/download` endpoint supports CSV and JSON export of your scan history. You can also generate PDF reports for individual domains or monthly monitoring summaries.

### How does monitoring work?

You pick a domain, choose a frequency (daily/weekly/monthly), and select what to watch. The system runs automated scans on schedule and emails you when something changes. See [[Monitoring]] for details.
