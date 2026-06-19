## Lesson 29: Sending Emails and SMS with Python

In previous lessons, we have taught you how to use Python programs to automatically generate Excel, Word, and PDF documents. Now we can go a step further by sending the generated documents to specified recipients via email, and then notifying them via SMS that we have sent the email. These tasks can be easily accomplished with Python programs.

### Sending Emails

In today's era of highly developed instant messaging software, email is still one of the most widely used applications on the internet. Companies send job offer letters to applicants, websites send activation link to users, banks promote their financial products to customers — almost all of these are done via email, and these tasks should be automated by programs.

We can use HTTP (Hypertext Transfer Protocol) to access website resources. HTTP is an application-level protocol built on top of TCP (Transmission Control Protocol), which provides reliable data transmission services for many application-level protocols. To send emails, we need to use SMTP (Simple Mail Transfer Protocol), which is also an application-level protocol built on TCP. It specifies the details of how the email sender communicates with the mail server. Python simplifies these operations into the `SMTP_SSL` object through the `smtplib` module. Through the `login` and `send_mail` methods of this object, you can complete the email sending operation.

Let's first try sending a very simple email without attachments, images, or other hypertext content. Sending an email first requires connecting to a mail server. We can set up our own mail server, but this is not beginner-friendly. However, we can choose to use third-party email services. For example, I have registered an account at <www.126.com>. After logging in, I can enable SMTP service in the settings, thus obtaining a mail server. The specific operations are as follows.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820190307.png" alt="Enable SMTP Service" width="95%">

![Get Authorization Code](https://github.com/jackfrued/mypic/raw/master/20210820190816.png)

Scan the QR code above with your phone to obtain an authorization code by sending an SMS. After the SMS is sent successfully, click "I have sent" to get the authorization code. The authorization code needs to be kept safe, because once leaked, others could impersonate you to send emails. Next, we can write the code to send the email, as shown below.

```Python
import smtplib
from email.header import Header
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText

# Create the email body object
email = MIMEMultipart()
# Set sender, recipient, and subject
email['From'] = 'xxxxxxxxx@126.com'
email['To'] = 'yyyyyy@qq.com;zzzzzz@1000phone.com'
email['Subject'] = Header('First Half Year Work Report', 'utf-8')
# Add email body content
content = """According to German media reports, on the 9th local time, members of the German Train Drivers' Union voted
to hold a nationwide strike starting from the 10th local time. The freight transport strike began at 19:00 on the 10th local time.
Subsequently, from 2:00 on the 11th to 2:00 on the 13th, passenger and railway infrastructure across Germany will strike for 48 hours."""
email.attach(MIMEText(content, 'plain', 'utf-8'))

# Create SMTP_SSL object (connect to mail server)
smtp_obj = smtplib.SMTP_SSL('smtp.126.com', 465)
# Login with username and authorization code
smtp_obj.login('xxxxxxxxx@126.com', 'Mail server authorization code')
# Send email (sender, recipient, email content (string))
smtp_obj.sendmail(
    'xxxxxxxxx@126.com',
    ['yyyyyy@qq.com', 'zzzzzz@1000phone.com'],
    email.as_string()
)
```

To send an email with attachments, you just need to process the attachment content into BASE64 encoding, and it will be almost no different from ordinary text content. BASE64 is a representation method based on 64 printable characters for representing binary data. It is commonly used in situations where binary data needs to be represented, transmitted, or stored, and email is one such application. For readers who don't understand this encoding method, I recommend reading the article [Base64 Notes](http://www.ruanyifeng.com/blog/2008/06/base64.html). In previous content, we also mentioned that Python's standard library `base64` module provides support for BASE64 encoding and decoding.

The following code demonstrates how to send an email with attachments.

```Python
import smtplib
from email.header import Header
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from urllib.parse import quote

# Create the email body object
email = MIMEMultipart()
# Set sender, recipient, and subject
email['From'] = 'xxxxxxxxx@126.com'
email['To'] = 'zzzzzzzz@1000phone.com'
email['Subject'] = Header('Please Check the Certificate of Resignation', 'utf-8')
# Add email body content (content with HTML tags)
content = """<p>Dear former colleague:</p>
<p>The certificate of resignation you need is attached. Please check it!</p>
<br>
<p>Best regards!</p>
<hr>
<p>Sun Meili</p>"""
email.attach(MIMEText(content, 'html', 'utf-8'))
# Read the file to be attached
with open(f'resources/Wang Dachui Certificate of Resignation.docx', 'rb') as file:
    attachment = MIMEText(file.read(), 'base64', 'utf-8')
    # Specify content type
    attachment['content-type'] = 'application/octet-stream'
    # Encode Chinese filename into percent encoding
    filename = quote('Wang Dachui Certificate of Resignation.docx')
    # Specify how to handle the content
    attachment['content-disposition'] = f'attachment; filename="{filename}"'

# Create SMTP_SSL object (connect to mail server)
smtp_obj = smtplib.SMTP_SSL('smtp.126.com', 465)
# Login with username and authorization code
smtp_obj.login('xxxxxxxxx@126.com', 'Mail server authorization code')
# Send email (sender, recipient, email content (string))
smtp_obj.sendmail(
    'xxxxxxxxx@126.com',
    'zzzzzzzz@1000phone.com',
    email.as_string()
)
```

For your convenience in implementing email sending with Python, I have encapsulated the above code into a function. When using it, you just need to adjust the mail server domain, port, username, and authorization code.

```Python
import smtplib
from email.header import Header
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from urllib.parse import quote

# Mail server domain (modify as needed)
EMAIL_HOST = 'smtp.126.com'
# Mail server port (usually 465)
EMAIL_PORT = 465
# Login account for the mail server (modify as needed)
EMAIL_USER = 'xxxxxxxxx@126.com'
# Authorization code for SMTP service (modify as needed)
EMAIL_AUTH = 'Mail server authorization code'


def send_email(*, from_user, to_users, subject='', content='', filenames=[]):
    """Send email
    
    :param from_user: Sender
    :param to_users: Recipient(s), multiple recipients separated by semicolons
    :param subject: Email subject
    :param content: Email body content
    :param filenames: Path(s) of files to attach
    """
    email = MIMEMultipart()
    email['From'] = from_user
    email['To'] = to_users
    email['Subject'] = subject

    message = MIMEText(content, 'plain', 'utf-8')
    email.attach(message)
    for filename in filenames:
        with open(filename, 'rb') as file:
            pos = filename.rfind('/')
            display_filename = filename[pos + 1:] if pos >= 0 else filename
            display_filename = quote(display_filename)
            attachment = MIMEText(file.read(), 'base64', 'utf-8')
            attachment['content-type'] = 'application/octet-stream'
            attachment['content-disposition'] = f'attachment; filename="{display_filename}"'
            email.attach(attachment)

    smtp = smtplib.SMTP_SSL(EMAIL_HOST, EMAIL_PORT)
    smtp.login(EMAIL_USER, EMAIL_AUTH)
    smtp.sendmail(from_user, to_users.split(';'), email.as_string())
```

### Sending SMS

Sending SMS is also a common feature in projects. Website registration codes, verification codes, and marketing information are basically sent to users via SMS. Sending SMS requires the support of a third-party platform. Below, we will use the [Luosimao Platform](https://luosimao.com/) as an example to introduce how to send SMS with a Python program. We will not go into details about account registration and SMS service purchasing here. You can consult the platform's customer service.

![Luosimao Platform](https://github.com/jackfrued/mypic/raw/master/20210820194421.png)

Next, we can use the `requests` library to send an HTTP request to the SMS gateway provided by the platform. By passing the recipient's phone number and SMS content as parameters, we can send the SMS. The code is as follows.

```Python
import random

import requests


def send_message_by_luosimao(tel, message):
    """Send SMS (calling Luosimao SMS gateway)"""
    resp = requests.post(
        url='http://sms-api.luosimao.com/v1/send.json',
        auth=('api', 'key-KEY_ASSIGNED_AFTER_REGISTRATION'),
        data={
            'mobile': tel,
            'message': message
        },
        timeout=10,
        verify=False
    )
    return resp.json()


def gen_mobile_code(length=6):
    """Generate a mobile verification code of specified length"""
    return ''.join(random.choices('0123456789', k=length))


def main():
    code = gen_mobile_code()
    message = f'Your SMS verification code is {code}. Never tell it to anyone! 【Python Mini Course】'
    print(send_message_by_luosimao('13500112233', message))


if __name__ == '__main__':
    main()
```

The above request to Luosimao's SMS gateway `http://sms-api.luosimao.com/v1/send.json` will return data in JSON format. If it returns `{'error': 0, 'msg': 'OK'}`, it means the SMS was sent successfully. If the `error` value is not `0`, you can check the official [development documentation](https://luosimao.com/docs/api/) to understand which part went wrong. Common error types for the Luosimao platform are shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820195505.png" alt="Common Error Types" style="zoom:50%;">

Currently, most SMS platforms require that the SMS content must include a signature. The image below shows the SMS signature I configured on the Luosimao platform, "【Python Mini Course】". For SMS involving sensitive content, you also need to configure an SMS template in advance. Interested readers can research this on their own. Generally, to prevent SMS from being misused, platforms will also require setting up an "IP whitelist." If you are unsure how to configure it, you can consult the platform's customer service.

![Configure SMS Signature](https://github.com/jackfrued/mypic/raw/master/20210820194653.png)

Of course, there are many SMS platforms in China. Readers can choose according to their needs (usually considering budget, SMS delivery rate, ease of use, etc.). If you need to use SMS services in commercial projects, it is recommended to purchase package services from SMS platforms.

### Brief Summary

In fact, sending emails, like sending SMS, can also be done by calling third-party services. In actual commercial projects, it is recommended to set up your own mail server or purchase third-party services to send emails. This is a more reliable choice.
