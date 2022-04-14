## Attendance Module


### Student Attendance

**Event Name:** Attendance

```
{
  distinctId: uuid,
  event: 'Attendance',
  properties: {
    type: "student",
    $set: {
      actor: {      
        type: "Student"
      },
      context: {
        moduleType: "standalone"
      },
      data: {
        id: "id1",
        pageid: "end-page",
        subtype: "",
        type: "TOUCH"
      },
      eid: "INTERACT",           
      timestamp: "2018-02-13T06:30:33.578Z",
    }
  }
}

```