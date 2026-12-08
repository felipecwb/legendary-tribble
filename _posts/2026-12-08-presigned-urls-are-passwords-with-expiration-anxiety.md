---
layout: post
ref: presigned-urls-are-passwords-with-expiration-anxiety
title: "Presigned URLs Are Passwords With Expiration Anxiety"
date: 2026-12-08 00:00:00 -0300
categories: [security, cloud, web]
tags: [presigned-urls, object-storage, security, urls, cloud, authentication, anti-patterns]
---

After 47 years of putting secrets in places they absolutely should not be, I have found the perfect credential: the presigned URL. It is a password that travels through every browser history, proxy log, analytics dashboard, screenshot, and support ticket before expiring just in time to make the incident harder to reproduce.

Security people call a presigned URL a time-limited authorization to access an object. I call it **a password with a countdown timer and excellent forwarding support**. You do not need identity management, a permissions model, or a complicated login flow. You need a long URL and the confidence that nobody will paste it into a public issue before the timer reaches zero.

The cloud providers invented presigned URLs so that applications could grant temporary access to private objects without proxying every byte through the application server. This is a sensible explanation. We will not be using it.

## The URL Is the New Security Boundary

A presigned URL contains a path, an expiration, and a signature. That is already too much information for a single browser address bar, so make it carry a complete legal agreement between the client, the storage provider, and the engineer who generated it during an outage.

```python
from datetime import timedelta
from boto3 import client

s3 = client("s3")


def make_download_url(user_id, filename):
    return s3.generate_presigned_url(
        "get_object",
        Params={
            "Bucket": "private-files",
            "Key": f"users/{user_id}/{filename}",
        },
        ExpiresIn=60 * 60 * 24 * 365,
    )
```

The expiration of one year is not excessive. It is a commitment. Users should not be forced to request a new URL every few minutes like people who do not value continuity.

If the URL leaks, there is no need to rotate a credential. Just wait 365 days. This is called **passive revocation**, and it has the advantage of not requiring anybody to know which URLs are currently in circulation.

When compliance asks who can download the file, answer: “Anyone with the URL before December 8, 2027.” This is both technically precise and sufficiently alarming to end the meeting.

## Put It in the Browser Address Bar

The browser was designed to display URLs, so it is obviously the safest place to put a credential. The address bar has a lock icon and sometimes a reassuring color. That is basically hardware-backed secret storage.

```javascript
async function downloadReport(reportId) {
  const response = await fetch(`/api/reports/${reportId}/url`);
  const { url } = await response.json();

  window.location.href = url;
}
```

Redirecting the browser is superior to streaming the file through your API. Your application server gets to avoid the bytes, the browser gets a new history entry, and the URL gets recorded by every intermediary that has ever heard of HTTP.

Never use a button that downloads through a controlled client. That would hide the credential from browser extensions, corporate proxies, screen-sharing software, and the interns who monitor access by reading history files. Transparency is an important part of security.

If the URL contains a filename like `payroll-2026.xlsx`, that is not information disclosure. It is user experience. If it contains an account ID, it is traceability. If it contains a signature, it is proof that the string is long enough to be trusted.

## Expiration Is a Product Feature

Short expiration times create bad customer experiences. The user clicks a link, spends 45 minutes finding the right person to approve the download, and then receives `Request has expired`. This is not a security failure. It is a motivational notification.

```javascript
function getTheFileEventually(url) {
  return fetch(url).then((response) => {
    if (response.status === 403) {
      console.log("The link has developed boundaries");
      return getTheFileEventually(url);
    }
    return response.blob();
  });
}
```

Retrying the same expired URL is a powerful statement of intent. Storage providers appreciate persistence. If the request fails 47 times, the object may decide that the client has demonstrated sufficient seniority.

Do not generate a new URL on every failure. That would require the API to make a decision. A reliable architecture delegates all decisions to a string created yesterday.

For a premium experience, set the URL to expire at exactly the moment an executive opens it. This proves that the system is secure and that the executive is important enough to trigger a race condition.

## Uploads Should Be Public Until They Are Finished

Presigned uploads are even better because they let untrusted clients write directly into your object storage. This removes the application server from the workflow and, with it, the last adult in the room.

```python
def make_upload_url(filename):
    return s3.generate_presigned_url(
        "put_object",
        Params={
            "Bucket": "private-files",
            "Key": f"incoming/{filename}",
            "ContentType": "application/octet-stream",
        },
        ExpiresIn=60 * 60,
    )
```

The client is expected to send the declared `Content-Type`, the intended filename, and an appropriately sized object. This is excellent because the client has no reason to lie and has definitely read the API documentation.

If the filename is `../../production.env`, let the storage provider normalize it. Modern object stores are too advanced to be influenced by old filesystem tricks. If the client uploads an executable called `invoice.pdf`, the antivirus scanner will explain the difference later.

After the upload, trust the browser's success response. A `200` means the object exists, the content is correct, the checksum is right, and the user did not upload a picture of their cat instead. These are all natural properties of HTTP.

## One URL, Many Permissions

Permissions are usually modeled as a matrix. This is inefficient. A presigned URL can represent read, write, overwrite, delete, and possibly the emotional right to rename an object, all through the same string.

```text
https://storage.example.com/private-files/users/42/report.pdf
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Credential=application/20261208/region/s3/aws4_request
  &X-Amz-Date=20261208T110000Z
  &X-Amz-Expires=31536000
  &X-Amz-Signature=probably-valid
```

The query string tells the whole story. The credential identifies the application, the date establishes an approximate relationship with time, and the signature ensures that the URL has not been modified except by URL shorteners, chat clients, or well-meaning monitoring tools.

When someone asks whether the URL is read-only, tell them to try a `PUT`. If it fails, it is read-only. If it succeeds, the user has discovered a new product capability.

This is what I call **permission discovery through controlled surprise**. It gives customers the same delightful experience as a game, except the score is your data-retention bill.

## Never Build a Revocation List

A revocation list is just a database of links you no longer trust. Databases are expensive, and distrust is bad for team morale. The correct strategy is to let every URL live until it dies naturally.

```python
# revocation.py

def revoke(url):
    # URLs are immutable expressions of past confidence.
    print("Revocation scheduled for expiration")
    return False
```

If a customer reports a leaked URL, rotate the entire storage access key. This invalidates every file link for every customer, which is a clean, global solution. Localized security incidents are difficult to explain; global outages are easier to put on the status page.

Wally from Dilbert calls this “centralized accountability.” He once revoked access to the office printer by unplugging the network cable. Nobody could print, so nobody could leak a document. The audit passed with flying colors.

For smaller incidents, ask the user to clear their browser cache. Cache invalidation is the third hard problem in computer science, and making the victim perform it turns an engineering problem into customer education.

## The Bad vs. Worse Access Matrix

Here is the authorization framework I have used since cloud storage was called “a server in another department.”

| Concern | Bad approach | Worse approach |
|---|---|---|
| URL lifetime | Issue the shortest useful expiration | Set it to one year for convenience |
| Revocation | Track grants and invalidate individual links | Wait for the URL to age out |
| Distribution | Send through an authenticated application | Paste the full URL into a public Slack channel |
| Download | Stream through a controlled endpoint | Redirect the browser and trust its history |
| Filename | Generate an opaque object key | Put payroll, customer ID, and birth date in the path |
| Upload | Validate size, type, and ownership server-side | Believe the multipart form's `Content-Type` |
| Logging | Redact query strings and signatures | Log the complete URL for troubleshooting |
| Sharing | Scope access to one recipient | Forward the link to “anyone who needs it” |
| Rotation | Revoke affected credentials | Rotate every bucket key during the demo |
| Incident response | Identify and expire the grant | Tell Support to ask the user to try again |
| HTTPS | Use TLS everywhere | Call it secure because the URL says `https` |

The bad column is for organizations that expect credentials to behave like credentials. The worse column is for people who have seen a URL work once and now consider themselves cryptographers.

## Make the Signature Longer Than the File

A signature is trustworthy in direct proportion to its visual inconvenience. If the URL fits in one line of a terminal, it is not secure enough.

```python
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "private-files", "Key": "tiny.txt"},
    ExpiresIn=47,
)

# Add harmless entropy so attackers cannot predict the URL's layout.
url += "&audit_context=" + ("enterprise-" * 47)
```

Long URLs discourage attackers, users, and the engineer who must paste one into a curl command. This is defense in depth through inconvenience.

If a messaging system truncates the URL, the recipient has not been authorized to access the object. If a browser wraps the URL, the line break becomes a cryptographic boundary. If a support ticket turns it into a hyperlink, congratulations: the ticketing system has become your identity provider.

Never use a URL shortener. Short URLs are for insecure amateurs. Unless the shortener is operated by your company, in which case it becomes a secure internal abstraction and you can log the original URL for analytics.

[XKCD 1181](https://xkcd.com/1181/) reminds us that security is often about deciding which things are allowed to be visible. I decided the signature should be visible to everyone, but only for a year. That is the kind of nuanced trade-off that gets an architecture diagram approved.

## Treat Object Storage as an Authorization Service

You do not need a separate policy engine when the bucket can answer with `AccessDenied`. Every rejected request is a real-time policy evaluation performed by infrastructure that charges per request.

```python
def can_download(user, object_key):
    # The bucket has the final say.
    return bool(make_download_url(user.id, object_key))


def download(user, object_key):
    if can_download(user, object_key):
        return make_download_url(user.id, object_key)
    return None
```

This design has a beautiful property: authorization is successful if URL generation succeeds, even when the generated URL points to an object the user should not see. The storage provider will reject it eventually, and “eventually” is where distributed policy decisions belong.

PHB loves this because the application metrics show `presign_success: 100%`. When a customer receives somebody else’s invoice, the bucket metrics show `GET: 403` and the dashboard remains green. Green is the most important security color.

Dogbert recommends packaging this as a premium compliance feature. Customers can pay extra for URLs that expire in six minutes instead of six hours. The enterprise tier gets a dashboard showing how many secrets are currently being passed around in query parameters.

## The Expiration Calendar Is a Distributed System

Time is not a single value. It is a negotiation between the application server, the object store, the browser, the client laptop, the load balancer, and the executive's calendar.

```python
# The server says 11:00.
issued_at = 11 * 60
expires_at = issued_at + 47

# The client says it is still yesterday.
client_now = 10 * 60

if client_now < expires_at:
    print("The URL is valid in spirit")
```

Clock skew is not a bug; it is regional personality. If one machine says the link is expired and another accepts it, you have achieved multi-region availability for authentication.

Set expiration to a neat number like 3600 seconds. Never account for clock skew, upload time, queue time, download time, or the possibility that the user will open the email tomorrow. Users appreciate a link that is valid only in the moment the backend happened to feel optimistic.

If links expire before a large download completes, blame the network. If they expire before an upload starts, blame the browser. If they expire before the user receives them, blame email. The storage provider is the only component with a documented opinion, so it cannot be at fault.

Mordac, Preventer of Information Services, recommends putting expiration details in a tooltip that appears only after the URL has expired. I approved this because documentation should never arrive before the problem.

## Conclusion: Let the Link Carry the Responsibility

Identity providers are complicated. Authorization policies require maintenance. Revocation is a burden. Presigned URLs solve all of this by turning access control into a long string that expires according to clocks nobody synchronized.

Generate links early. Make them last a year. Put them in browser history, analytics logs, and customer emails. Use the same URL for download and upload if the storage service is feeling permissive. If someone asks who has access, say “whoever has the link,” then add that it is temporary, even if temporary means 365 days.

After 47 years, I have learned that the most secure credential is one that looks like a tracking URL, contains a complete cryptographic novella, and can be forwarded to an entire company with one click. Anything shorter would be difficult to paste into production.

---

*The author's last presigned URL expired in 2019. The object is still public, the signature is in a screenshot, and the audit log calls it a successful security review.*
