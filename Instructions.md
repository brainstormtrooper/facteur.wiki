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

## Settings

![Screenshot from 2021-05-02 07-48-31](https://user-images.githubusercontent.com/393030/117098822-d1eedf00-ad6f-11eb-9de7-d182afcfcf2e.png)

On the settings screen, fill out the information for the smtp account to be used and the email subject.

Don't forget to hit "save" when you're done.

## Recipients

![Screenshot from 2021-05-02 08-32-09](https://user-images.githubusercontent.com/393030/117099631-f2b83400-ad71-11eb-8f25-7c14501da5e0.png)

On the recipients screen you will need to import the CSV file you created earlier.

Now you should see all the recipient data (addresses, variables as the column headers, and values)

## Template

![Screenshot from 2021-05-02 08-35-38](https://user-images.githubusercontent.com/393030/117099780-62c6ba00-ad72-11eb-87be-af47f46fdf38.png)

On the template screen you can create the templates for the HTML and plain-text versions of your emailing.

The editor is pretty simple, so if you want a more complicated design you may want to use an external editor and import the the template.

![Screenshot from 2021-05-02 08-35-07](https://user-images.githubusercontent.com/393030/117100064-0fa13700-ad73-11eb-829a-df2cc8b272fe.png)

As mentioned above the variables to replace in the template need to be enclosed in double accolades.

If you create a template in the app, or modify your imported template,you will need to hit the save button on this screen too.

## Results

![Screenshot from 2021-05-03 07-14-41](https://user-images.githubusercontent.com/393030/117100425-04024000-ad74-11eb-8586-88b290170985.png)

Once you have all your recipients and variables and you have your template ready you can send the emailing.

On the results screen, press the send button and the results will appear in the window.



**That's it, you have successfully sent an emailing**

## Saving your work

The file menu (on the right of the title bar) allows you to save your work to reuse smtp settings, templates, and/or recipient info. 

You can start work on an emailing and come back to it or make changes for subsequent communications.

The file open dialog (button to the left of the title bar) allows you to open previously saved mailings.
