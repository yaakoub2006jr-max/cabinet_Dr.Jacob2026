<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Your Dental Appointment - Dr. Jacob</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }
        
        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        
        .header p {
            font-size: 1.2em;
            opacity: 0.9;
        }
        
        .content-wrapper {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .info-card {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        
        .info-card h2 {
            color: #667eea;
            margin-bottom: 20px;
            font-size: 1.5em;
        }
        
        .info-section {
            margin-bottom: 25px;
        }
        
        .info-section h3 {
            color: #333;
            margin-bottom: 10px;
            font-size: 1.1em;
        }
        
        .info-section p, .info-section ul {
            color: #666;
            line-height: 1.6;
        }
        
        .info-section ul {
            list-style: none;
            padding-left: 0;
        }
        
        .info-section ul li {
            padding: 8px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .info-section ul li:before {
            content: "✓ ";
            color: #667eea;
            font-weight: bold;
            margin-right: 8px;
        }
        
        .contact-info {
            background: #f8f9ff;
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
        }
        
        .contact-info p {
            margin: 10px 0;
            color: #333;
        }
        
        .contact-info strong {
            color: #667eea;
        }
        
        .form-container {
            background: white;
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        
        .form-container h2 {
            color: #667eea;
            margin-bottom: 10px;
            font-size: 1.8em;
        }
        
        .form-container .subtitle {
            color: #666;
            margin-bottom: 30px;
            font-size: 1em;
        }
        
        .form-embed {
            min-height: 600px;
            border: none;
            width: 100%;
        }
        
        .how-it-works {
            background: white;
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            margin-bottom: 40px;
        }
        
        .how-it-works h2 {
            color: #667eea;
            text-align: center;
            margin-bottom: 30px;
            font-size: 2em;
        }
        
        .steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }
        
        .step {
            text-align: center;
            padding: 20px;
        }
        
        .step-number {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
            font-weight: bold;
            margin: 0 auto 15px;
        }
        
        .step h3 {
            color: #333;
            margin-bottom: 10px;
        }
        
        .step p {
            color: #666;
            line-height: 1.6;
        }
        
        .cta-button {
            display: inline-block;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            transition: transform 0.3s ease;
        }
        
        .cta-button:hover {
            transform: translateY(-2px);
        }
        
        @media (max-width: 768px) {
            .content-wrapper {
                grid-template-columns: 1fr;
            }
            
            .header h1 {
                font-size: 1.8em;
            }
            
            .form-container, .info-card {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🦷 Welcome to Dr. Jacob's Dental Practice</h1>
            <p>Book your appointment in minutes - We'll confirm within 24 hours</p>
        </div>
        
        <div class="how-it-works">
            <h2>How It Works</h2>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Fill the Form</h3>
                    <p>Complete our simple appointment request form with your details and preferred time</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Instant Confirmation</h3>
                    <p>Receive an immediate email confirming we received your request</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>We Contact You</h3>
                    <p>Our team reviews and confirms your appointment within 24 hours</p>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <h3>Visit Us</h3>
                    <p>Come to your appointment and receive quality dental care</p>
                </div>
            </div>
        </div>
        
        <div class="content-wrapper">
            <div class="info-card">
                <h2>Why Choose Us?</h2>
                
                <div class="info-section">
                    <h3>Our Services</h3>
                    <ul>
                        <li>Regular Cleanings & Check-ups</li>
                        <li>Emergency Dental Care</li>
                        <li>Dental Consultations</li>
                        <li>Preventive Care</li>
                        <li>Cosmetic Dentistry</li>
                    </ul>
                </div>
                
                <div class="info-section">
                    <h3>What to Expect</h3>
                    <p>After submitting your request, you'll receive:</p>
                    <ul>
                        <li>Immediate email confirmation</li>
                        <li>Call or email within 24 hours</li>
                        <li>Appointment confirmation details</li>
                        <li>Calendar reminder</li>
                    </ul>
                </div>
                
                <div class="contact-info">
                    <h3>Contact Information</h3>
                    <p><strong>📞 Phone:</strong> +213 699 793 355</p>
                    <p><strong>📧 Email:</strong> itsme.yaakoub2026@gmail.com</p>
                    <p><strong>📍 Address:</strong> Algerie Alger Douzi 3</p>
                </div>
                
                <div class="info-section" style="margin-top: 20px;">
                    <h3>Office Hours</h3>
                    <p style="color: #333;">Monday - Friday: 9:00 AM - 6:00 PM<br>
                    Saturday: 9:00 AM - 2:00 PM<br>
                    Sunday: Closed</p>
                </div>
            </div>
            
            <div class="form-container">
                <h2>Book Your Appointment</h2>
                <p class="subtitle">Click the button below to open our booking form</p>
                
                <div style="text-align: center; padding: 60px 20px;">
                    <div style="font-size: 4em; margin-bottom: 20px;">📋</div>
                    <h3 style="color: #667eea; margin-bottom: 15px;">Ready to Book?</h3>
                    <p style="color: #666; margin-bottom: 30px; line-height: 1.6;">
                        Our secure booking form will open in a new window.<br>
                        It only takes 2 minutes to complete!
                    </p>
                    <a href="https://jacobmooon.app.n8n.cloud/form/f8f261f8-16c7-40f6-b20a-15620295730d" 
                       target="_blank"
                       style="display: inline-block; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 18px 45px; border-radius: 50px; text-decoration: none; font-weight: bold; font-size: 1.1em; box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4); transition: transform 0.3s ease;">
                        📅 Open Booking Form
                    </a>
                    <p style="color: #999; margin-top: 20px; font-size: 0.9em;">
                        The form will open in a new tab
                    </p>
                </div>
                
                <div style="margin-top: 20px; padding: 15px; background: #fff3cd; border-left: 4px solid #ffc107; border-radius: 5px;">
                    <p style="color: #856404; margin: 0;">
                        <strong>Note:</strong> This is a request form. Your appointment will be confirmed by our staff within 24 hours. For urgent matters, please call us directly.
                    </p>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
