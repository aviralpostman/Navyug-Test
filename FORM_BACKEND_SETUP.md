# Contact Form Backend Setup Guide

## 📧 Where Does the Contact Form Data Go?

Currently, the contact form is **frontend-only** and doesn't send data anywhere. When someone submits the form, it shows a success message but the data is only logged to the browser console.

## 🚀 Backend Integration Options

### Option 1: Simple Email Service (Recommended for Small Business)

#### Using Formspree (Easiest - No Coding Required)
1. Go to [formspree.io](https://formspree.io)
2. Sign up for free account
3. Create a new form
4. Replace the form tag in `index.html`:

```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- Keep all existing form fields -->
</form>
```

#### Using EmailJS (JavaScript-based)
1. Sign up at [emailjs.com](https://www.emailjs.com/)
2. Set up email service (Gmail, Outlook, etc.)
3. Add EmailJS script to your HTML
4. Update the JavaScript form handler

### Option 2: Custom Backend Server

#### Using Node.js + Express
Create a simple server that receives form data and sends emails:

```javascript
// server.js
const express = require('express');
const nodemailer = require('nodemailer');
const app = express();

app.use(express.json());

app.post('/contact', async (req, res) => {
    const { companyName, contactPerson, email, phone, message } = req.body;
    
    // Send email using nodemailer
    const transporter = nodemailer.createTransporter({
        service: 'gmail',
        auth: {
            user: 'your-email@gmail.com',
            pass: 'your-app-password'
        }
    });
    
    await transporter.sendMail({
        from: email,
        to: 'info@navyugservice.com',
        subject: `New Inquiry from ${companyName}`,
        html: `
            <h3>New Corporate Inquiry</h3>
            <p><strong>Company:</strong> ${companyName}</p>
            <p><strong>Contact Person:</strong> ${contactPerson}</p>
            <p><strong>Phone:</strong> ${phone}</p>
            <p><strong>Email:</strong> ${email}</p>
            <p><strong>Message:</strong> ${message}</p>
        `
    });
    
    res.json({ success: true });
});

app.listen(3000);
```

#### Using PHP (Traditional Web Hosting)
Most shared hosting providers support PHP:

```php
<?php
// contact.php
if ($_POST) {
    $companyName = $_POST['companyName'];
    $contactPerson = $_POST['contactPerson'];
    $email = $_POST['email'];
    $phone = $_POST['phone'];
    $message = $_POST['message'];
    
    $to = 'info@navyugservice.com';
    $subject = 'New Inquiry from ' . $companyName;
    $body = "
        Company: $companyName
        Contact Person: $contactPerson
        Phone: $phone
        Email: $email
        Message: $message
    ";
    
    mail($to, $subject, $body);
    
    echo json_encode(['success' => true]);
}
?>
```

### Option 3: Database Storage

#### Using Firebase (Google)
1. Set up Firebase project
2. Enable Firestore database
3. Add Firebase SDK to your website
4. Store form submissions in database

#### Using Supabase (Open Source Alternative)
1. Create Supabase project
2. Set up database table for inquiries
3. Use Supabase client to insert data

### Option 4: Third-Party Form Services

#### Netlify Forms (If hosting on Netlify)
Simply add `netlify` attribute to your form:
```html
<form name="contact" netlify>
```

#### Google Forms Integration
1. Create Google Form with same fields
2. Get the form action URL
3. Submit data to Google Sheets automatically

## 🔧 Current Form Handler Update

To integrate any backend, update the JavaScript in `script.js`:

```javascript
// Replace the existing form handler with:
contactForm.addEventListener('submit', async function(e) {
    e.preventDefault();
    
    const formData = new FormData(contactForm);
    const formObject = {};
    formData.forEach((value, key) => {
        formObject[key] = value;
    });
    
    try {
        // Send to your backend
        const response = await fetch('/contact', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formObject)
        });
        
        if (response.ok) {
            showNotification('Thank you! We will contact you within 24 hours.', 'success');
            contactForm.reset();
        } else {
            showNotification('Sorry, there was an error. Please try again.', 'error');
        }
    } catch (error) {
        showNotification('Sorry, there was an error. Please try again.', 'error');
    }
});
```

## 📊 What Data is Collected?

The form currently collects:
- **Company Name** (required)
- **Contact Person** (required)
- **Phone Number** (required)
- **Email Address** (required)
- **Number of Employees** (optional)
- **Service Type** (optional)
- **Additional Requirements** (optional)

## 🔒 Security Considerations

1. **Validate all inputs** on the server side
2. **Sanitize data** to prevent XSS attacks
3. **Use HTTPS** for form submissions
4. **Implement rate limiting** to prevent spam
5. **Add CAPTCHA** for additional protection

## 💰 Cost Comparison

| Solution | Cost | Complexity | Features |
|----------|------|------------|----------|
| Formspree | Free (50 submissions/month) | Very Easy | Email notifications |
| EmailJS | Free (200 emails/month) | Easy | Direct email sending |
| Custom Server | $5-20/month hosting | Medium | Full control |
| Firebase | Free tier available | Medium | Database + real-time |
| Netlify Forms | Free (100 submissions/month) | Very Easy | Built-in spam protection |

## 🎯 Recommended Setup for Navyug Service

For a corporate catering business, I recommend:

1. **Start with Formspree** - Quick setup, professional appearance
2. **Add email notifications** to multiple team members
3. **Set up auto-responder** to acknowledge inquiries
4. **Later upgrade** to custom solution with CRM integration

## 📞 Next Steps

1. Choose your preferred backend solution
2. Set up the service (Formspree, custom server, etc.)
3. Update the form action/handler in the code
4. Test the form thoroughly
5. Set up email notifications for your team

Would you like me to help you implement any of these solutions?
