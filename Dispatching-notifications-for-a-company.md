# Your company does something that should create a notification for subscribed users to view. 

Notifications for a company is an array in their data model that stores the datetime and the content. 
```
  notifications: { type: Array },
    'notifications.$': Object,
    'notifications.$.datetime': Date,
    'notifications.$.content': String,
```
This meteor method for companies allows notifications to be pushed to a company's `notifications` array by passing just the company ID and the content for the message.
```
  addNotification: function (company_id, message) {
    check(company_id, String);
    check(message, String);

    const notification = {
      datetime: Date.now(),
      content: message,
    };

    Companies.update(company_id, { $push: { notifications: notification } });
  },
```

When we call a Meteor mongo database command like `insert`, sometimes they will accept a callback function. These functions get fired off once the transaction has completed and will do something different for success or failure of the action. 
## warning
Every meteor collection action like update or insert has different callback params. Insert uses error and the id, but Update uses error and # of documents affected. Be sure to check the meteor docs if you're lost. 

```
function addData(data) {
  console.log(`  Adding: ${data.name}`);
  Companies.insert(data, (err, id) => Meteor.call('addNotification', id, `${data.name} has joined Teleskope!`));
}
```
If we look at this example, upon adding a default company, we pass in a callback function. The callback either returns an error if failed or the `_id` of the created document if success. So the callback adds a notification with the ID of the company on success. `Meteor.call()` is how we call created meteor methods. First argument is your named method as a string, then any additional arguments to your method. 


