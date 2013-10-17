[Back to REST API](https://github.com/jhillyerd/inbucket/wiki/REST-API)

Retrieve message body

### URI

`GET /mailbox/{name}/{id}`

### Params

* `name` - name of the mailbox the message belongs to
* `id` - identifier of the message to retrieve

### Output

* The Inbucket version of the message headers (same as returned by [GET /mailbox/{name}](https://github.com/jhillyerd/inbucket/wiki/REST-GET-mailbox))
* The decoded Text and HTML portions of the MIME body of the email
* The parsed SMTP headers (not converted to UTF-8)

### Example

Request: `curl -i -H "Accept: application/json" http://localhost:9000/mailbox/swaks/20131016T164638-0001`

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8
    Expires: -1
    Content-Length: 810
    Date: Thu, 17 Oct 2013 21:51:59 GMT
    
    {
        "Mailbox": "swaks",
        "Id": "20131016T164638-0001",
        "From": "jamehi03@server.com",
        "Subject": "Swaks HTML",
        "Date": "2013-10-16T16:46:38.646370568-07:00",
        "Size": 705,
        "Body": {
            "Text": "This is a test mailing.\r\n\r\nThis should be clickable: http://google.com/\r\n",
            "Html": "<html>\n<body>\n<p>This is a test mailing <b>in HTML</b></p>\n\n<p>This should be clickable: [...]"                                                      },
        "Header": {
            "Content-Type": [
                "multipart/alternative; boundary=\"----=_MIME_BOUNDARY_000_62717\""
            ],
            "Date": [
                "Wed, 16 Oct 2013 16:46:38 -0700"
            ],
            "From": [
                "jamehi03@server.com"
            ],
            "Mime-Version": [
                "1.0"
            ],
            "Subject": [
                "Swaks HTML"
            ],
            "To": [
                "swaks@inbucket.local"
            ]
        }
    }