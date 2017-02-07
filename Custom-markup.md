If you want a form for your website, we recommend you to create your own form, your own markup.

You need the following :

| Field name | Type |
|--------|--------|
| Name | Text |
| Email | Text - _or email_ |
| Subject | Text |
| Message | Text Area |
| Send | Button |

The following class :

| Classes | Location |
|---------|----------|
| `.ContactUsForm` | In the `<form>` element |
| `.confirm-container` | In a seperated `<div>` |

Here is an example :
```html
<div class="confirm-container">
    <!--This will contain the confirmation when the email is successfully sent-->
</div>
<form class="ContactUsForm" role="form"
      data-request="{{ contactForm }}::onMailSent"
      data-request-update="'{{ contactForm }}::confirm': '.confirm-container'">

    <div class="form-groups">
        <div class="form-group">
            <input type="text" class="form-control" value=""  name="name" placeholder="Enter name">
        </div>
        <div class="form-group">
            <input type="text" class="form-control" value="" name="email" placeholder="Enter Email">
        </div>
        <div class="form-group">
            <input type="text" class="form-control" value="" name="subject" placeholder="Enter Subject">
        </div>
        <div class="form-group">
            <textarea class="form-control" value="" name="body" placeholder="Enter Message" cols="30" rows="10"></textarea>
        </div>
        <button type="submit" class="btn btn-primary btn-lg pull-right">Send</button>
    </div>
</form>
```