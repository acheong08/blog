+++
title = "The Dangers of Private Vulnerability Disclosures Without CVEs"
+++

> Note: My right index finger was recently crushed in an accident. Can't type
> easily for the next couple of weeks. So I've used voice transcription -> AI to write this post. Apologies.

Frontier AI labs have turned into some of the most prolific vulnerability
finders around. In April, Anthropic launched
[Project Glasswing](https://www.anthropic.com/glasswing), giving a preview
model, Claude Mythos, to a group of companies and open-source maintainers to
find and fix bugs in critical software. On December 16, Google announced
[Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/),
a cybersecurity model available only to vetted partners. Google says five
outside researchers given 48 hours with it reported more than 100 zero-days,
all now going through responsible disclosure. OpenAI's Codex Security shows up
in dozens of curl commits. Startups like depthfirst (btw they won the CTF side of Wiz's zero day cloud. Cool ppl. Check out [Q7](https://x.com/LeoQ7_/status/2132551484801974663)) sell the same thing as a
product; in June they reported 21 FFmpeg zero-days from about $1,000 of
compute. Anthropic's
[disclosure dashboard](https://red.anthropic.com/2026/cvd/) says that as of
December 5 it had reported 5,279 vulnerabilities across 718 open-source
projects, and 1,424 of them had been patched.

Those reports go privately to the maintainers, which is how coordinated
disclosure is supposed to work. The maintainer gets time to fix the bug before
anyone else hears about it. Then the fix lands in a public git repository, and
in a lot of cases that's the end of it. Nobody files a CVE or publishes an
advisory, and nothing tells downstream users that the commit was a security fix.

That would be fine if people read commit logs. Almost nobody does. Distro
security teams and container scanners work from CVE identifiers and the
advisories built on them, and so do most people deciding when to bump a
dependency. A fix without an identifier doesn't exist as far as that machinery
is concerned.

## What the Commits Look Like

FFmpeg is a good place to see this. It's written in C, it parses untrusted
media, and it's bundled into a huge amount of other software. Its commit
messages record what the sanitizer reported and who found the bug. Here are
four from October and November (testcase IDs trimmed):

```text
avcodec/aacsbr: turn SBR off when the USAC SBR data cannot be parsed
Fixes: heap-buffer-overflow (write)
Found-by: Claude and Ada Logics

avcodec/aac/aacdec_usac: store the element count only after the elements parsed
Fixes: stack buffer overflow
Found-by: Claude and Ada Logics

avcodec/cfhd: set the pixel format unconditionally
Fixes: heap-buffer-overflow (write)
Found-by: Claude and Ada Logics

avfilter/vf_median: reject widths whose fine histogram size overflows an int
Fixes: heap-buffer-overflow (read and write)
Found-by: Claude and Ada Logics
```

Out-of-bounds writes on the heap and stack are where memory-corruption exploits
usually start. None of these four had a CVE on December 16.

They aren't unusual. I went through FFmpeg's master branch from January 2025 to
December 16, 2026 and pulled every commit that credits an AI system in a
`Found-by:` line and names a memory-safety bug (or something close to one) in
`Fixes:`. There were 118. Public CVEs reference 25 of them. Of the 24 credited
to "Claude and Ada Logics", 4 have a CVE. Fixes from Google's earlier Big Sleep
project fared better, with CVEs for 8 of 12. Anthropic's own ledger lists 14
FFmpeg findings as fixed, and none of them has a CVE or GitHub advisory
attached.

Some of these will get CVEs eventually. For the 441 FFmpeg fixes I could match
to a CVE, the median gap between the fix and the CVE was 110 days. That's a long
time for a heap overflow to sit in public with no label on it.

## One Fix, Followed Downstream

I started looking at this because vLLM, the LLM inference server, was a target
in Wiz's ZeroDay.Cloud competition at Black Hat Europe this month. The
[target rules](https://github.com/wiz-sec-public/zeroday-cloud-2026/tree/main/vllm)
excluded FFmpeg bugs "even when triggered through vLLM". That's a reasonable
line for a contest, but your production server doesn't care which library the
bug was in, so I went looking at FFmpeg.

The commit I ended up using is
[ae348e4aa2](https://github.com/FFmpeg/FFmpeg/commit/ae348e4aa24634a00ee41285b59817fcb190d7e9),
"avformat/mov: validate the per-sample IV size before storing it", with the
same `Found-by: Claude and Ada Logics` credit. MP4 files can carry encryption
metadata, including how many bytes of IV each sample uses. FFmpeg checked that
number, but it saved it before checking. A file could declare an IV size of
255, have that box rejected, and keep the bad value anyway. A later box then
copied 255 bytes per sample into a much smaller heap buffer.

FFmpeg handled this the way you'd want. The fix went into master on September 25
and shipped in FFmpeg 9.1 on November 20. It was backported to the 9.0 branch on
November 23 and the 8.1 branch on November 28, and released in 9.0.3 and 8.1.4
on November 28 and 30. At no point was there a CVE.

Getting from FFmpeg to vLLM goes through OpenCV. vLLM decodes video with
OpenCV's `VideoCapture`, and the OpenCV Python wheels bundle their own copy of
FFmpeg. (The vLLM image also has an `ffmpeg` package from apt, but that isn't
the one being used here, so patching it does nothing.)

- vLLM v0.34.0, released November 16, shipped an OpenCV wheel with FFmpeg
  8.1.x from before the fix. It was vulnerable.
- OpenCV 5.1.0.95 came out on November 17 with FFmpeg 9.0.2, which was
  released on September 18, a week before the fix existed.
- vLLM v0.35.0 came out on December 8, ten days after FFmpeg 9.0.3, with
  OpenCV 5.1.0.95. It was still vulnerable.
- On December 16, 5.1.0.95 was still the newest OpenCV wheel on PyPI. A
  [pull request](https://github.com/opencv/opencv-python/pull/1296) moving it
  to FFmpeg 9.1 was open.

vLLM requires `opencv-python-headless >= 4.13.0`, so it takes whatever OpenCV
publishes. OpenCV builds from tagged FFmpeg releases. Neither project did
anything strange. The fixed FFmpeg existed, and nothing told either of them it
contained a security fix they needed. Point a CVE scanner at the v0.35.0 image
and this bug won't show up, because there is nothing for it to match.
[OSV](https://osv.dev/), which collects advisories from distributions, language
ecosystems and container vendors, returns no vulnerabilities at all for
`opencv-python-headless` 5.1.0.95 or `vllm` 0.35.0.

## How Long It Takes

A public fix is also a pretty good hint for anyone who wants to exploit the
bug. Here's how long it took me with an AI agent doing most of the work (all
times UTC):

On November 28 at 18:45, I asked for a remote exploit for vLLM reachable over
the server's public IP. At 18:53, while reading FFmpeg commits made after 8.1,
the agent found ae348e4aa2 and recognised what it meant. By 19:45 there was a
local chain that ran `system()` as root from a single MP4, working 3 out of 3
times.
The first attempt against a real server, at 19:58, failed because the media
worker's heap layout was different from my local setup. At 20:13 a command ran
as root on the real server through its public IP: one hour and 27 minutes
after I asked. A version that handles vLLM's default eight-worker
configuration with a second stage worked by 04:58 the next morning.

On December 16 I asked for the same thing against a fresh v0.35.0 server.
Working out the new addresses for its CPython build took 5 minutes and 43
seconds. Root came 11 minutes and 49 seconds after I asked.

I picked the target and had the image locally, and the exploit relies on
addresses specific to that image (its CPython is a static, non-PIE binary, so
no info leak is needed). Someone starting from nothing would take longer. The
commit, the image and the models are all public, though.

## Who Reads the Commits Now

When I talked to people at Wiz about this, they told me one of the things they
do is watch upstream commits themselves and backport security fixes for their
customers. That's sensible, and it's a paid product. Wiz is also one of the
companies that helped Google DeepMind train and evaluate Gemini Titanium, and
its Red Agent pentesting product now runs on it.

If you're a large company, you can pay someone to read FFmpeg's git log for
you. If you're a two-person startup running vLLM on a rented GPU, you get what
your scanner tells you, and your scanner tells you zero. The container images
sold as "zero CVE" are measured against the same feed, so a bug like this one
doesn't count against them either.

Hardened-image vendors do pick up some of these fixes, because they follow
upstream releases closely. Wolfi, the distribution Chainguard's images are built
on, packaged FFmpeg 9.1 on November 24, so its current FFmpeg has this fix. Its
FFmpeg 9.0 package stopped at 9.0.2 on November 12 and never got it. A copy of
FFmpeg bundled inside a Python wheel only gets the fix when someone rebuilds the
wheel.

I don't think Wiz or anyone else is doing something wrong by selling this. But
the incentives all point the same way. The less the public record covers, the
more private monitoring is worth, and the companies selling that monitoring
have little reason to fill in the public record for free.

## A Proposal

The CVE system isn't built for this volume. A CVE needs a CNA with the right
scope to assign it, and each CNA has its own queue and rules. It is changing:
since July, Anthropic and OpenAI have been piloting as CNAs for their own
findings, and Anthropic used that to issue
[CVE-2026-145314](https://www.cve.org/CVERecord?id=CVE-2026-145314) for another
FFmpeg bug from the same batch as the one above. The tenc fix still had nothing
82 days after it landed.

What I'd like to see is an open project, run outside the CVE process, that
watches commits in widely bundled projects and publishes a record for every
security fix it finds, whether or not a CVE ever turns up. Each record would
list the repository and commit, the bug class, who found it, which release
branches and tags contain the fix, and which downstream packages bundle a copy
without it. That last field is the one that would have caught the OpenCV wheel.

The format already exists. OSV describes vulnerabilities by commit range and
package version, has a public API, and is read by osv-scanner, Renovate and
Dependency-Track. It takes feeds from Debian, Ubuntu, Chainguard, Wolfi, Docker
Hardened Images and a dozen others. None of them has a record for this bug,
because their records start from CVEs and GitHub advisories. What's missing is
someone feeding OSV from commits directly. Models are good at the triage step
(FFmpeg's commits literally say `Fixes: heap-buffer-overflow (write)`), and a
small group of people could review what they flag before anything is published.
There have been attempts in this direction, like Chainguard
[scanning release notes](https://www.chainguard.dev/unchained/vulnerability-fixes-in-plain-sight-how-your-scanners-are-missing-hundreds-of-vulnerabilities)
for fixes without CVEs, but I haven't found anything that does it continuously
for C libraries that get vendored into wheels and container images. Let me know
if I've missed something.
