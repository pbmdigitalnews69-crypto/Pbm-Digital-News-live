<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PBM Digital News Channel</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background-color: #007bff;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #333;
            overflow: hidden;
        }
        nav ul {
            list-style-type: none;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
        }
        nav ul li {
            margin: 0 15px;
        }
        nav ul li a {
            color: white;
            text-decoration: none;
            padding: 14px 20px;
            display: block;
        }
        nav ul li a:hover {
            background-color: #575757;
        }
        main {
            padding: 20px;
        }
        section {
            margin-bottom: 40px;
        }
        .news-article {
            background-color: white;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px;
            position: fixed;
            width: 100%;
            bottom: 0;
        }
        form {
            max-width: 500px;
            margin: 0 auto;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
        }
        button {
            background-color: #007bff;
            color: white;
            padding: 10px;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>

    <header>
        <h1>PBM Digital News Channel</h1>
        <p>झारखंड और भारत से ब्रेकिंग न्यूज, वेरिफाइड रिपोर्ट्स और इनसाइटफुल एनालिसिस।</p>
        <p>Trusted source of breaking news, verified reports, and insightful analysis from Jharkhand and across India.</p>
    </header>

    <nav>
        <ul>
            <li><a href="#home">होम / Home</a></li>
            <li><a href="#about">अबाउट / About</a></li>
            <li><a href="#news">न्यूज / News</a></li>
            <li><a href="#contact">कॉन्टैक्ट / Contact</a></li>
        </ul>
    </nav>

    <main>
        <section id="home">
            <h2>स्वागत है! / Welcome!</h2>
            <p>PBM Digital News Channel झारखंड की प्रमुख न्यूज चैनल है जो सच्ची और विश्वसनीय खबरें प्रदान करती है।</p>
            <p>We are committed to delivering accurate news from Jharkhand and India.</p>
            <iframe width="560" height="315" src="https://www.youtube.com/embed/videoseries?list=UU_PBM_DIGITAL_NEWS" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
        </section>

        <section id="about">
            <h2>हमारे बारे में / About Us</h2>
            <p>PBM Digital News Channel एक विश्वसनीय न्यूज स्रोत है जो झारखंड और पूरे भारत से ब्रेकिंग न्यूज, वेरिफाइड रिपोर्ट्स और इनसाइटफुल एनालिसिस प्रदान करता है। हम सच्चाई और निष्पक्षता के प्रति प्रतिबद्ध हैं।</p>
            <p>PBM Digital News Channel is a trusted source of breaking news, verified reports, and insightful analysis from Jharkhand and across India. We are committed to truth and impartiality.</p>
            <p>फॉलो करें: <a href="https://www.youtube.com/@PBM_DIGITAL_NEWS" target="_blank">YouTube</a> | <a href="https://in.linkedin.com/in/pbm-digital-608624383" target="_blank">LinkedIn</a></p>
        </section>

        <section id="news">
            <h2>लेटेस्ट न्यूज / Latest News</h2>
            <div class="news-article">
                <h3>चिरेका में ₹750 करोड़ का घोटाला? / Corruption in Chireka?</h3>
                <p>विस्तृत रिपोर्ट: PPE के बिना मजदूरी और बड़े घोटाले की जांच।</p>
                <p>Detailed report: Labor without PPE and investigation into major scam.</p>
            </div>
            <div class="news-article">
                <h3>बिहार MLA की झारखंडी फैमिली / Jharkhandi Family of Bihar MLA</h3>
                <p>मिहिजाम में जश्न: सुजीत की जीत पर उत्सव।</p>
                <p>Celebrations in Mihijam after Sujit's victory.</p>
            </div>
            <!-- यहां और न्यूज आर्टिकल्स ऐड कर सकते हैं -->
        </section>

        <section id="contact">
            <h2>संपर्क करें / Contact Us</h2>
            <form id="contactForm">
                <input type="text" placeholder="आपका नाम / Your Name" required>
                <input type="email" placeholder="आपका ईमेल / Your Email" required>
                <textarea placeholder="आपका मैसेज / Your Message" required></textarea>
                <button type="submit">सेंड / Send</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 PBM Digital News Channel. All Rights Reserved.</p>
        <p>Follow us on <a href="https://www.youtube.com/@PBM_DIGITAL_NEWS" target="_blank" style="color: #fff;">YouTube</a> | <a href="https://in.linkedin.com/in/pbm-digital-608624383" target="_blank" style="color: #fff;">LinkedIn</a></p>
    </footer>

    <script>
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Your message has been sent! (This is a demo)');
        });
    </script>

</body>
</html>
