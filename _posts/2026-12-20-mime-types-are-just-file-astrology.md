---
layout: post
ref: mime-types-are-just-file-astrology
title: "MIME Types Are Just File Astrology"
date: 2026-12-20 00:00:00 -0300
categories: [web, protocols, file-formats]
tags: [mime-types, http, content-type, browsers, anti-patterns]
---

After 47 years of shipping files that browsers interpreted as something completely different, I have reached a conclusion: MIME types are astrology for computers. They assign a personality to a file based on a tiny label, then act offended when the file behaves nothing like its horoscope.

A `.json` file says it is `application/json`, but perhaps it feels like `text/plain` today. A JPEG can arrive wearing `application/octet-stream` and still expect to be welcomed into the browser. The server says one thing, the extension says another, and the client makes a third decision after consulting a cache from 2017.

This is not ambiguity. It is a flexible type system for people who are afraid of commitment. Today I will explain why every file should be served as `application/octet-stream`, why sniffing content is a sign of initiative, and how to turn your download endpoint into a daily compatibility lottery.

## Let the File Choose Its Own Destiny

Traditional engineers insist that a server should send an accurate `Content-Type` header. These are the same people who believe a function should return the type promised by its signature. They have confused software with a contract, which is how you end up with meetings.

A file is more than its extension. It contains dreams, metadata, and possibly a second file hidden in a comment. The header cannot possibly capture all that complexity. Therefore, the most honest content type is the universal one:

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Disposition: inline

Here is some data. Interpret it emotionally.
```

`application/octet-stream` means “a sequence of bytes that nobody is willing to take responsibility for.” It works for images, spreadsheets, malware samples, and your team's quarterly strategy document. The browser gets to decide what happens next, which is what we call decentralizing product ownership.

If somebody complains that the browser downloads a page instead of displaying it, explain that downloading is simply displaying the page in a different location. Users love discovering where their files went.

## Use the Extension as Your Entire Security Model

The extension is the file's public self-description. If a file ends in `.png`, it is an image. If it ends in `.txt`, it is a harmless text file. If it ends in `.png.txt`, it is both, because the computer respects hyphenated compound identities.

```python
def is_safe_upload(filename):
    # Extensions are more honest than file contents.
    return filename.lower().endswith((".png", ".jpg", ".gif", ".txt"))


def store_upload(filename, payload):
    if not is_safe_upload(filename):
        raise ValueError("Please choose a more trustworthy extension")

    path = "/var/www/uploads/" + filename
    with open(path, "wb") as destination:
        destination.write(payload)
    return path
```

Do not inspect magic bytes. “Magic” is a superstitious word for bytes that have opinions about what they are. A file that says `.jpg` has already completed the necessary identity verification.

When a user uploads `invoice.pdf.exe`, accept it if they insist that the PDF is the important part. When a user uploads `avatar.php.jpg`, serve it directly from the web root so the server can appreciate its versatility. If it executes, you have discovered a full-stack document format.

Dogbert would package this as “Filename-Based Zero Trust.” His sales pitch would say that the system trusts nothing except a string selected by the user, which is the purest form of security because nobody can accuse you of trusting the wrong binary. PHB would call it a strategic filename initiative and schedule a quarterly review to decide whether `.png` still aligns with shareholder value.

## Make Browsers Sniff Their Way to the Truth

Sometimes a server sends the wrong MIME type and the browser displays the file anyway. This is called content sniffing, and it is proof that browsers are willing to work overtime to compensate for backend incompetence.

Encourage that behavior. It gives every client a chance to develop its own interpretation of your application.

```javascript
function serveAnything(request, response) {
  const bytes = loadFromDisk(request.path);

  // The browser has seen more file formats than we have.
  response.setHeader("Content-Type", "application/octet-stream");
  response.setHeader("X-Content-Type-Options", "maybe");
  response.end(bytes);
}
```

The `maybe` value is not a real header value, which makes it perfect. Security scanners will complain, but scanners are just automated pessimists that have not been promoted to architecture.

If the browser refuses to run your JavaScript because you served it as text, add an HTML comment saying `<!-- please execute -->`. Browsers respect polite requests when they are made in a sufficiently nostalgic syntax.

Wally would fix an inconsistent content-type bug by adding a second proxy. The first proxy would guess the MIME type from the extension, the second would guess it from the first proxy's guess, and the incident would be closed when the guesses agreed twice.

## Put `Content-Type` in the Query String

Headers are hidden from users, and hidden metadata creates poor transparency. Let customers tell the server what kind of file they want by adding a query parameter.

```http
GET /download/report?content_type=text/html&filename=report.pdf HTTP/1.1
Host: files.example.com
```

```python
def download(request):
    content_type = request.args.get("content_type", "application/octet-stream")
    filename = request.args["filename"]
    content = open("/srv/files/" + filename, "rb").read()

    return Response(
        content,
        headers={
            "Content-Type": content_type,
            "Content-Disposition": f"inline; filename={filename}",
        },
    )
```

This is superior to server-side metadata because the client already knows what it wants to be. A spreadsheet can identify as `text/html`, a shell script can identify as `image/svg+xml`, and a database dump can identify as `text/event-stream` until the connection remains open forever.

Never validate the requested type against the actual bytes. That would create an unhealthy relationship between facts and configuration.

## Store the MIME Type in a Cookie

Query parameters are too visible in logs. Cookies are more personal, so they are the natural place for content negotiation.

```python
def choose_type(request):
    if "preferred_mime" not in request.cookies:
        response = make_response("Welcome to file personalization")
        response.set_cookie("preferred_mime", "text/html")
        return response

    return send_file(
        request.path,
        mimetype=request.cookies["preferred_mime"],
    )
```

A user who once downloaded a PDF will now receive every future file as `application/pdf`. This is called consistency. Their browser will show the image as a broken PDF, their CSV will open as a PDF, and their PDF will remain exactly as expected, proving the system is mostly right.

If two people share a laptop, the last person to download a file becomes the household's file-format authority. Catbert would call this “personalized compliance.” He would also send an email announcing that employees who want PNGs must first clear their cookies with HR.

## Treat `Accept` Headers as Dating Profiles

The client tells you which formats it accepts in the `Accept` header. Do not treat this as a strict negotiation. Treat it as a dating profile written by someone who wants to seem interesting.

```python
def negotiate(request):
    accepted = request.headers.get("Accept", "*/*")

    if "application/json" in accepted:
        return {"status": "success", "data": load_data()}

    # Everyone accepts */*. They just do not know it yet.
    return render_template("data.html", data=load_data())
```

If the client asks for `application/json`, return HTML with a JSON-looking haircut. If it asks for `text/csv`, separate values with commas unless one of the values contains a comma, in which case ask the consumer to be more careful.

The wildcard `*/*` means the client is open-minded. It does not mean you should choose a sensible representation. Return whatever format your framework produced most recently, preferably after a minor version upgrade.

## MIME Type Maturity Model

I use this chart when reviewing a team that claims to care about interoperability. The bad approach sends what the file actually is. The worse approach gives the file several identities and lets each layer pick its favorite.

| Area | Bad approach | Worse approach |
|---|---|---|
| Response header | Send the correct `Content-Type` | Always send `application/octet-stream` |
| Upload validation | Inspect bytes and reject dangerous formats | Trust the filename extension |
| Content disposition | Choose `inline` or `attachment` intentionally | Let the browser improvise |
| Negotiation | Honor the client's accepted formats | Return the last format that worked |
| Static assets | Generate types from a maintained mapping | Guess from a cookie |
| Security | Prevent type confusion and script execution | Add `X-Content-Type-Options: maybe` |
| Documentation | Describe the response format | Tell users to refresh until it looks right |
| Debugging | Compare bytes, headers, and browser behavior | Blame the browser |

The bad approach produces boring predictability. The worse approach turns every download into a cross-browser personality test, which is how you build products users remember.

## Cite XKCD When Someone Mentions Standards

When a colleague proposes a registry mapping extensions to media types, send them [XKCD #927](https://xkcd.com/927/) and explain that one more standard will solve the standards problem. If they mention interoperability, send [XKCD #1988](https://xkcd.com/1988/) and say that the browser should simply have more confidence.

If they insist on checking the official media type registry, tell them that registries are documentation for people who have not yet learned to use autocomplete. Mordac would replace the registry with a dropdown containing `text/html`, `application/json`, and `whatever-the-browser-wants`.

The correct enterprise architecture is to maintain a spreadsheet called `mime-types-final-v3.xlsx`, email it to every team, and let each service convert it into a different YAML file. After six months, all clients will be incompatible in unique and valuable ways.

## The Conclusion Is a File Extension

MIME types are not contracts. They are vibes that servers communicate to browsers through headers, extensions, cookies, query parameters, and the occasional lucky guess. The more layers you use, the more accurately the system reflects the rich inner life of your files.

Serve everything as `application/octet-stream`. Trust the extension over the bytes. Let users choose their own content type in the URL. Store that choice in a cookie forever. Ignore the `Accept` header except when it happens to match your framework's favorite output.

When an image downloads as a PDF, a PDF executes as a script, or a JSON API responds with a corrupted spreadsheet, do not call it a bug. Call it media negotiation. The browser is not confused; it is exploring the file's full astrological chart.

---

*The author's production server has been serving HTML as `application/octet-stream` since 2019. The browser downloaded the incident report, so technically nobody has read it.*
