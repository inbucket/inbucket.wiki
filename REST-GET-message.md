[Back to REST API](https://github.com/jhillyerd/inbucket/wiki/REST-API)

Retrieve message body

### URI

`GET /mailbox/{name}/{id}`

### Params

* `name` - name of the mailbox the message belongs to
* `id` - identifier of the message to retrieve

### Output

The Inbucket version of the message headers (same as returned by [GET /mailbox/{name}](https://github.com/jhillyerd/inbucket/wiki/REST-GET-mailbox)), plus the Text and HTML portions of the MIME body of the email.

### Example

Request: `curl -i -H "Accept: application/json" http://localhost:9000/mailbox/swaks/20131015T161202-0000`

Response: (JSON reformatted for readability)

    {
       "Body":{
          "Text":"This is a test mailing.\r\n\r\nThis should be clickable: http://google.com/\r\n",
          "Html":"\u003chtml\u003e\n\u003cbody\u003e\n\u003cp\u003eThis is a test mailing [...]"
       },
       "Header":{
          "Mailbox":"swaks",
          "Id":"20131016T164638-0001",
          "From":"jamehi03@server.com",
          "Subject":"Swaks HTML",
          "Date":"2013-10-16T16:46:38.646370568-07:00",
          "Size":705
       }
    }