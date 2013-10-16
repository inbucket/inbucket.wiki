[Back to REST API](https://github.com/jhillyerd/inbucket/wiki/REST-API)

List contents of mailbox.

### URI

`GET /mailbox/{name}`

### Params

* `name` - name of the mailbox to list the contents of

### Output

A JSON array of message header maps, containing the following fields:
* `Mailbox` - name of the mailbox the message belongs to
* `Id` - message identifier, will be unique for this mailbox, but not across mailboxes
* `From` - message sender
* `Subject` - message subject line
* `Date` - date message was received (not the date specified by SMTP headers) in [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) format.
* `Size` - size of headers + message in bytes

### Example

Request: `curl -i -H "Accept: application/json" http://localhost:9000/mailbox/swaks`

Response: (JSON reformatted for readability)

    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8
    Expires: -1
    Content-Length: 686
    Date: Tue, 15 Oct 2013 23:54:36 GMT

    [
      {
          "Mailbox":"swaks",
          "Id":"20131015T161202-0000",
          "From":"jamehi03@server.com",
          "Subject":"Swaks Plain Text",
          "Date":"2013-10-15T16:12:02.231532239-07:00",
          "Size":264
      },
      {
          "Mailbox":"swaks",
          "Id":"20131015T161202-0001",
          "From":"jamehi03@server.com",
          "Subject":"Swaks HTML",
          "Date":"2013-10-15T16:12:02.292145012-07:00",
          "Size":705
      },
      {
          "Mailbox":"swaks",
          "Id":"20131015T161202-0002",
          "From":"jamehi03@server.com",
          "Subject":"Swaks Attachment",
          "Date":"2013-10-15T16:12:02.358027334-07:00",
          "Size":4802
      },
      {
          "Mailbox":"swaks",
          "Id":"20131015T161202-0003",
          "From":"jamehi03@server.com",
          "Subject":"Test of ȇɲʢȯȡɪɴʛ",
          "Date":"2013-10-15T16:12:02.424206527-07:00",
          "Size":2946
      }
    ]
