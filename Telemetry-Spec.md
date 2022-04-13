## Attendance Module

**Event Name:** Attendance

```
{
  distinctId: `candidate:${data?.phone_number}`,
  event: 'Attendance',
  properties: {
    type: "student",
    $set: {
      actor: {
        id: "student",
        type: "User"
      },
      context: {
        moduleType: "standalone"
      },
      edata: {
        id: "id1",
        pageid: "end-page",
        subtype: "",
        type: "TOUCH"
      },
      eid: "INTERACT",     
      object: {
        id: "id1",
        type: "Content",
        ver: "1.0"
      },     
      timestamp: "2018-02-13T06:30:33.578Z",
    }
  }
}

```