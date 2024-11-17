# Usage instructions

## Preparation

Before you get going with the emailer, there are a couple of things to prepare in advance.

### Template

You might want to create your email template in an external editor such as Blue Griffon or Bluefish and then import it into the emailer.

In order to parse the values into the template for each recipient, you will need to reference your variables with {{variable}} (double accolades).

[I'm making a page on that here](../Making-email-templates).

More on that to come.

### Recipients

You will need to prepare a CSV file with the recipient information.

This file needs to have a headings row (first row) with "address" as the first column. Each subsequent column name will be a variable in the email template you create.

each row will start with the email address of the recipient followed by the values to assign to each variable.

Example:

```
address,name,likes
recipient1@email.com,Bob,red cars
recipient2@otheremail.com,Tom,fast cars
recipient3@email.com,Sam,luxury cars
```

### Connection

In order to send your mailing, you must first configure an SMTP connection.

This can be done right from the Settings screen by pressing the add connection button.

The connection configuration form is pretty straight forward.

Connections can also be imported and exported.

![Connection Settings](https://github.com/user-attachments/assets/9c0445b2-9152-462e-88f8-dd91c4f7a08c)


## Settings

![Main settings](https://github.com/user-attachments/assets/556877e7-4a41-4afe-b98a-43ad95b9c49f)

On the settings screen, fill out the information for the smtp account to be used and the email subject.

Don't forget to hit "save" when you're done.

## Recipients

![Recipients](https://github.com/user-attachments/assets/e796b9e0-9b76-4c7a-917c-41601632c4ad)

On the recipients screen you will need to import the CSV file you created earlier.

Now you should see all the recipient data (addresses, variables as the column headers, and values)

## Template

![Screenshot From 2024-11-17 12-31-01](https://github.com/user-attachments/assets/bfcc1c43-582b-4f05-ad89-dfde999cd3cb)


On the template screen you can create the templates for the HTML and plain-text versions of your emailing.

A panel on the right allows you to add attachments and inline (cid) images.

![Code view and side panel](https://github.com/user-attachments/assets/fe1f3830-d55e-47ee-bce9-bcf519bd88b1)

You can also preview your HTML template.

The editor is pretty simple, so if you want a more complicated design you may want to use an external editor and import the the template.

As mentioned above the variables to replace in the template need to be enclosed in double accolades.

If you create a template in the app, or modify your imported template,you will need to hit the save button on this screen too.

## Results

![Results](https://github.com/user-attachments/assets/1ddeaba3-63b4-4dcb-a5a1-053321dd9030)

Once you have all your recipients and variables and you have your template ready you can send the emailing.

On the results screen, press the send button and the results will appear in the window.



**That's it, you have successfully sent an emailing**

## Saving your work

The file menu (on the right of the title bar) allows you to save your work to reuse smtp settings, templates, and/or recipient info. 

You can start work on an emailing and come back to it or make changes for subsequent communications.

The file open dialog (button to the left of the title bar) allows you to open previously saved mailings.
