## Workflow Actions

An action is a single operation that can be executed in a workflow. For example, an action can be to insert a record in a database, send an email, issuing a token, etc.

January itself doesn't provide any actions rather each extension provides its own set of actions. _You can find the list of actions in the extension documentation._

**Insert a record in a database:** (database extension)

```ts
action.database.insert({
  outputName: 'order',
  table: useTable('orders'),
  columns: [useField('name', '@trigger:body.name')],
});
```

In this example, the action is to set a record in the `orders` table with the name from the request body where the id is equal to the id in the request path.

**Send an email:** (resend extension)

```ts
action.resend.sendEmail({
  from: 'onboarding@org.com',
  to: '@trigger:body.email',
  subject: 'Welcome to our platform',
  text: 'Hello, welcome to our platform',
});
```

In this example, the action is to send an email to the email in the request body with the subject `Welcome to our platform` and the text `Hello, welcome to our platform`.

#### Example: Send email to new users

You can also compose multiple actions in a workflow. For example, you can create a workflow that sends an email to new users when they sign up.

```ts
workflow('NewUserWorkflow', {
  tag: 'users',
  trigger: trigger.http({
    method: 'post',
    path: '/',
  }),
  actions: {
    addUser: action.database.insert({
      outputName: 'user',
      table: useTable('users'),
      columns: [useField('email', '@trigger:body.email')],
    }),
    sendEmail: action.resend.sendEmail({
      from: 'onboarding@org.com',
      to: '@trigger:body.email',
      subject: 'Welcome to our platform',
      text: 'Hello, welcome to our platform',
    }),
  },
});
```
