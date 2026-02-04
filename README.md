<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prabina Tiffin Services - Lanjigarh</title>
    <style>
        /* --- CSS Styles --- */
        :root {
            --primary-color: #ff6b35; /* Appetizing Orange */
            --secondary-color: #2e7d32; /* Fresh Green */
            --bg-light: #fff3e0;
            --text-dark: #333;
        }
        body { font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; color: var(--text-dark); line-height: 1.6; }
        
        /* Header & Hero */
        header { background: linear-gradient(135deg, var(--primary-color), var(--secondary-color)); color: white; padding: 30px 20px; text-align: center; }
        h1 { margin: 0; font-size: 2.5em; text-shadow: 2px 2px 4px rgba(0,0,0,0.2); }
        .subtitle { font-size: 1.2em; margin-top: 10px; font-weight: 300; }
        
        /* Lanjigarh Scenery Banner (Placeholder Image) */
        /* IMPORTANT: Replace the URL below with a photo of Lanjigarh */
        .hero-banner {
            background-image: url('https://images.unsplash.com/photo-1464822759023-d62e7d460930?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            height: 250px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.7);
            font-size: 2em;
            font-weight: bold;
        }

        /* Container */
        .container { max-width: 900px; margin: 20px auto; padding: 0 15px; }
        
        /* Intro */
        .intro-box { background: white; padding: 25px; border-radius: 12px; text-align: center; box-shadow: 0 4px 8px rgba(0,0,0,0.05); margin-bottom: 30px; }
        .intro-box h2 { color: var(--secondary-color); }

        /* Target Audience Section (Flexbox) */
        .audience-section { display: flex; flex-wrap: wrap; gap: 20px; margin-bottom: 30px; }
        .audience-card { flex: 1 1 300px; background: white; border-radius: 15px; overflow: hidden; box-shadow: 0 5px 15px rgba(0,0,0,0.1); border-top: 5px solid var(--primary-color); }
        .audience-card img { width: 100%; height: 200px; object-fit: cover; }
        .audience-content { padding: 20px; }
        .audience-card h3 { color: var(--primary-color); margin-top: 0; }
        .audience-card ul { padding-left: 20px; }
        .audience-card li { margin-bottom: 8px; }

        /* Menu Section */
        .menu-card { background: var(--bg-light); padding: 25px; border-radius: 12px; border: 2px dashed var(--secondary-color); margin-bottom: 30px; }
        .menu-item { display: flex; justify-content: space-between; border-bottom: 1px solid #ddd; padding: 10px 0; font-weight: 500; }
        .price { color: var(--secondary-color); font-weight: bold; }

        /* WhatsApp Button */
        .btn-whatsapp { display: flex; align-items: center; justify-content: center; padding: 15px 30px; background-color: #25D366; color: white; text-decoration: none; border-radius: 50px; font-weight: bold; font-size: 1.2em; margin: 30px auto; max-width: 400px; box-shadow: 0 4px 10px rgba(37, 211, 102, 0.4); transition: transform 0.2s; }
        .btn-whatsapp:hover { transform: scale(1.02); background-color: #20bd5a; }
        
        footer { text-align: center; padding: 20px; color: #777; font-size: 0.9em; }

        /* Responsive adjustments */
        @media (max-width: 600px) {
            h1 { font-size: 1.8em; }
            .hero-banner { font-size: 1.5em; height: 180px; }
        }
    </style>
</head>
<body>

    <header>
        <h1>Prabina Tiffin Services</h1>
        <div class="subtitle">Fueling Lanjigarh with Homemade Goodness</div>
    </header>

    <div class="hero-banner">
        Serving Lanjigarh Daily
    </div>

    <div class="container">
        
        <div class="intro-box">
            <h2>Welcome to Ghar ka Khana!</h2>
            <p>Based right here in Lanjigarh, we understand the need for healthy, hygienic, and timely meals. Whether you are studying hard or working a tough shift, Prabina takes care of your hunger with love.</p>
        </div>

        <div class="audience-section">
            
            <div class="audience-card">
                <img src="https://images.unsplash.com/photo-1509062522246-3755977927d7?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Happy School Students with Lunch">
                <div class="audience-content">
                    <h3>👩‍🏫 For DAV School Students</h3>
                    <p>Parents, worry no more about packing lunch boxes! We ensure your child gets nutritious, tasty meals they will actually finish.</p>
                    <ul>
                        <li>✅ Healthy veggies hidden in tasty dishes</li>
                        <li>✅ Hygienic preparation for growing kids</li>
                        <li>✅ Delivered before lunch break</li>
                    </ul>
                </div>
            </div>

            <div class="audience-card" style="border-top-color: var(--secondary-color);">
                <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Hardworking staff with safety gear">
                <div class="audience-content">
                    <h3 style="color: var(--secondary-color);">👷‍♂️ For Vedanta Workers</h3>
                    <p>A hard day's shift needs solid fuel. Get hearty, filling meals delivered to you so you can rest during your break instead of searching for food.</p>
                    <ul>
                        <li>✅ "Heavy" meals for high energy</li>
                        <li>✅ Timely delivery near site entry</li>
                        <li>✅ Affordable monthly plans</li>
                    </ul>
                </div>
            </div>

        </div>

        <div class="menu-card">
            <h2 style="text-align: center; color: var(--primary-color);">🍱 Today's Special Examples</h2>
            <div class="menu-item">
                <span>Student Mini Thali (Less Spice)</span>
                <span class="price">₹70</span>
            </div>
            <div class="menu-item">
                <span>Worker's Power Thali (Extra Rice/Roti)</span>
                <span class="price">₹100</span>
            </div>
            <div class="menu-item">
                <span>Sunday Special Chicken Meal</span>
                <span class="price">₹150</span>
            </div>
            <p style="text-align: center; font-size: 0.9em; margin-top: 15px;">*Contact us for full monthly subscription rates!</p>
        </div>

        <div style="text-align: center; margin-bottom: 40px;">
            <h3>Ready to Book Your Tiffin?</h3>
            <p>Tell us if you are a student parent or working professional, and we will suggest the best plan.</p>
            <a href="https://wa.me/919348854171?text=Hi%20Prabina%20Tiffin,%20I%20am%20interested%20in%20your%20service%20in%20Lanjigarh." class="btn-whatsapp">
                <span style="margin-right: 10px;">💬</span> Order on WhatsApp
            </a>
        </div>

    </div>

    <footer>
        &copy; 2024 Prabina Tiffin Services, Lanjigarh. All rights reserved.
    </footer>

</body>
</html>
