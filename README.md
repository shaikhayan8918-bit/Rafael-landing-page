# Rafael-landing-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Unbreakable Man Coaching Program - Build Bulletproof Discipline</title>
    <style>
        /* CSS Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            overflow-x: hidden;
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            background: #0a0a0a;
            color: #ffffff;
        }

        /* Container */
        .container {
            width: 100%;
            max-width: 800px;
            margin: 0 auto;
            padding: 0 1rem;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
            padding: 3rem 0;
            text-align: center;
            border-bottom: 3px solid #ff6b35;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .preheader {
            color: #ff6b35;
            font-size: 0.9rem;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 1rem;
        }

        .hero h1 {
            font-size: clamp(2.2rem, 5vw, 3.5rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            color: #ffffff;
        }

        .hero h1 span {
            color: #ff6b35;
        }

        .subheader {
            font-size: clamp(1.1rem, 3vw, 1.4rem);
            color: #cccccc;
            margin-bottom: 2rem;
            font-weight: 400;
        }

        /* VSL Icon */
        .vsl-container {
            margin: 2rem auto;
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            cursor: pointer;
        }

        .vsl-icon {
            width: 120px;
            height: 120px;
            background: linear-gradient(45deg, #ff6b35, #ff8c42);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            box-shadow: 0 8px 25px rgba(255, 107, 53, 0.3);
            transition: all 0.3s ease;
        }

        .vsl-icon:hover {
            transform: scale(1.05);
            box-shadow: 0 12px 35px rgba(255, 107, 53, 0.4);
        }

        .play-button {
            width: 0;
            height: 0;
            border-left: 25px solid #ffffff;
            border-top: 15px solid transparent;
            border-bottom: 15px solid transparent;
            margin-left: 5px;
        }

        .vsl-text {
            font-size: 0.9rem;
            color: #ff6b35;
            margin-top: 0.5rem;
            font-weight: bold;
        }

        /* CTA Button */
        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, #ff6b35, #ff8c42);
            color: #ffffff;
            padding: 1rem 2rem;
            font-size: 1.2rem;
            font-weight: bold;
            text-decoration: none;
            border-radius: 8px;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            margin: 1rem auto 0;
            border: none;
            cursor: pointer;
        }

        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(255, 107, 53, 0.3);
        }

        /* Section Styling */
        .section {
            padding: 3rem 0;
            border-bottom: 1px solid #333;
        }

        .section-title {
            font-size: clamp(1.8rem, 4vw, 2.5rem);
            font-weight: 800;
            margin-bottom: 2rem;
            text-align: center;
            color: #ffffff;
        }

        .section-title span {
            color: #ff6b35;
        }

        /* Typography */
        p {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
            color: #cccccc;
        }

        .emphasis {
            color: #ff6b35;
            font-weight: bold;
        }

        .large-text {
            font-size: 1.3rem;
            font-weight: 600;
            color: #ffffff;
        }

        /* Bullets */
        .bullet-list {
            margin: 2rem 0;
        }

        .bullet-item {
            background: #1a1a1a;
            border-left: 4px solid #ff6b35;
            padding: 1.5rem;
            margin-bottom: 1rem;
            border-radius: 0 8px 8px 0;
        }

        .bullet-feature {
            font-weight: bold;
            color: #ff6b35;
            font-size: 1.1rem;
        }

        .bullet-benefit {
            color: #ffffff;
            margin: 0.5rem 0;
        }

        .bullet-identity {
            color: #cccccc;
            font-style: italic;
        }

        /* Testimonial */
        .testimonial {
            background: #1a1a1a;
            padding: 2rem;
            border-radius: 12px;
            margin: 2rem 0;
            border-left: 5px solid #ff6b35;
        }

        .testimonial-text {
            font-size: 1.2rem;
            color: #ffffff;
            margin-bottom: 1rem;
            font-style: italic;
        }

        .testimonial-author {
            color: #ff6b35;
            font-weight: bold;
        }

        /* FAQ */
        .faq-item {
            margin-bottom: 2rem;
            background: #1a1a1a;
            padding: 1.5rem;
            border-radius: 8px;
        }

        .faq-question {
            font-weight: bold;
            color: #ff6b35;
            font-size: 1.2rem;
            margin-bottom: 1rem;
        }

        .faq-answer {
            color: #cccccc;
        }

        /* Stats Box */
        .stats-box {
            background: linear-gradient(45deg, #2d2d2d, #1a1a1a);
            padding: 2rem;
            border-radius: 12px;
            border: 2px solid #ff6b35;
            margin: 2rem 0;
            text-align: center;
        }

        .stat-number {
            font-size: 3rem;
            font-weight: 900;
            color: #ff6b35;
            display: block;
        }

        .stat-label {
            color: #ffffff;
            font-weight: bold;
            margin-bottom: 1rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .container {
                padding: 0 0.5rem;
            }
            
            .hero {
                padding: 2rem 0;
            }
            
            .section {
                padding: 2rem 0;
            }
            
            .vsl-icon {
                width: 100px;
                height: 100px;
            }
            
            .play-button {
                border-left: 20px solid #ffffff;
                border-top: 12px solid transparent;
                border-bottom: 12px solid transparent;
            }

            .stat-number {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .bullet-item {
                padding: 1rem;
            }
            
            .testimonial {
                padding: 1.5rem;
            }

            .stats-box {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <!-- HERO SECTION -->
    <section class="hero">
        <div class="container">
            <div class="preheader">For Men Ready to Stop Playing Small</div>
            
            <h1>Build <span>Bulletproof Discipline</span> and Become Unbreakable in 90 Days</h1>
            
            <p class="subheader">The complete coaching system that turns weak, comfort-seeking men into disciplined leaders... without years of trial and error</p>
            
            <div class="vsl-container">
                <div class="vsl-icon">
                    <div class="play-button"></div>
                </div>
                <div class="vsl-text">See How It Works</div>
            </div>
            
            <a href="#apply" class="cta-button">Book Your Strategy Call</a>
        </div>
    </section>

    <!-- PROBLEM IDENTIFICATION -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">You're Tired of Being <span>Weak</span></h2>
            
            <p class="large-text">Every day, you feel it...</p>
            
            <p>The gap between who you are and who you know you could be.</p>
            
            <p>You hit snooze because getting up is "too hard." You take warm showers because cold ones are "uncomfortable." You scroll your phone for hours because doing real work feels "overwhelming."</p>
            
            <p>You've tried everything:</p>
            
            <p>💔 Joined gyms you quit after three weeks</p>
            <p>💔 Downloaded habit apps you deleted when they got annoying</p>
            <p>💔 Read self-help books that inspired you for exactly one day</p>
            <p>💔 Watched motivational videos that wore off by lunch</p>
            
            <p class="emphasis">But nothing stuck. Nothing changed. Nothing worked.</p>
            
            <p>And now you're watching other men pass you by...</p>
            
            <p>Getting promoted while you stay stuck. Building businesses while you make excuses. Earning respect while you fade into the background.</p>
            
            <p class="large-text">The worst part?</p>
            
            <p>You KNOW you're capable of more. But every day you don't act on it, that voice gets quieter. That fire gets dimmer.</p>
            
            <p>Until one day, you'll look in the mirror and realize you became exactly what you swore you'd never be...</p>
            
            <p class="emphasis">Average. Weak. Forgettable.</p>
            
            <div class="testimonial">
                <p class="testimonial-text">"I was tired of being the guy who started things but never finished them. Tired of making promises to myself that I'd break by Thursday. I needed something that would actually work."</p>
                <p class="testimonial-author">- James, 31, Sales Manager</p>
            </div>
        </div>
    </section>

    <!-- ORIGIN STORY -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">From <span>Broken</span> to Bulletproof</h2>
            
            <p>Three years ago, I was exactly where you are.</p>
            
            <p>No discipline. No confidence. No respect... not even from myself.</p>
            
            <p>I'd wake up already defeated. Spend my days putting out fires instead of building something meaningful. Go to bed knowing I'd wasted another 24 hours I'd never get back.</p>
            
            <p>My relationships were falling apart. My career was stagnant. My bank account was embarrassing.</p>
            
            <p class="large-text">I was 29 years old and felt like my life was over before it started.</p>
            
            <p>That's when I stumbled onto something that changed everything...</p>
            
            <p>I discovered that discipline isn't built in your head. It's not about motivation or willpower or positive thinking.</p>
            
            <p class="emphasis">It's built in the moments when your body wants to quit and you prove you're stronger than your comfort.</p>
            
            <p>I started with cold showers. Just 30 seconds of cold water at the end of my regular shower.</p>
            
            <p>Then push-ups. Just 10 when I wanted to quit.</p>
            
            <p>Then putting my phone away. Just one hour without distractions.</p>
            
            <p>Small things. But they connected to something deeper.</p>
            
            <p>Each time I did something uncomfortable, I proved I could trust myself. Each time I kept a promise to myself, my confidence grew.</p>
            
            <p>Within 90 days, I was a different man.</p>
            
            <div class="stats-box">
                <span class="stat-number">90</span>
                <p class="stat-label">Days to Complete Transformation</p>
            </div>
            
            <p>But here's what I realized: Most men try to do this alone. They think they can figure it out themselves. They think they don't need help.</p>
            
            <p class="emphasis">That's exactly why they fail.</p>
        </div>
    </section>

    <!-- SOLUTION REVELATION -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">The <span>Unbreakable Man System</span></h2>
            
            <p class="large-text">After working with over 500 men in the past 2 years, I've perfected the exact system that builds bulletproof discipline.</p>
            
            <p>It's not about working harder. It's about rewiring your nervous system to crave challenge instead of comfort.</p>
            
            <p class="emphasis">Here's how it works:</p>
            
            <div class="bullet-list">
                <div class="bullet-item">
                    <div class="bullet-feature">Phase 1: Foundation (Days 1-30)</div>
                    <div class="bullet-benefit">We build your discipline foundation with cold exposure, movement, and phone control</div>
                    <div class="bullet-identity">You become the man who does what he says he'll do</div>
                </div>
                
                <div class="bullet-item">
                    <div class="bullet-feature">Phase 2: Acceleration (Days 31-60)</div>
                    <div class="bullet-benefit">We layer in advanced protocols for mental toughness, leadership, and goal execution</div>
                    <div class="bullet-identity">You become the man others look to for strength and direction</div>
                </div>
                
                <div class="bullet-item">
                    <div class="bullet-feature">Phase 3: Integration (Days 61-90)</div>
                    <div class="bullet-benefit">We make these habits automatic so they stick for life, not just 90 days</div>
                    <div class="bullet-identity">You become the man who never goes back to weakness</div>
                </div>
            </div>
            
            <p>This isn't another course you watch and forget. This isn't another book you read and shelf.</p>
            
            <p class="large-text">This is personal coaching. Direct mentorship. Someone in your corner who won't let you quit on yourself.</p>
            
            <div class="testimonial">
                <p class="testimonial-text">"I tried doing this stuff on my own for years. Having someone who's been there, who knows exactly when you're going to want to quit and how to push through... that's what made the difference."</p>
                <p class="testimonial-author">- Marcus, 28, Business Owner</p>
            </div>
        </div>
    </section>

    <!-- PRODUCT INTRODUCTION -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">The <span>Complete System</span></h2>
            
            <p class="large-text">When you join The Unbreakable Man Coaching Program, you get everything you need to build bulletproof discipline:</p>
            
            <div class="bullet-list">
                <div class="bullet-item">
                    <div class="bullet-feature">Weekly 1-on-1 Coaching Calls</div>
                    <div class="bullet-benefit">Direct access to me every week to troubleshoot, strategize, and stay accountable</div>
                    <div class="bullet-identity">You become the man who has expert guidance when he needs it most</div>
                </div>
                
                <div class="bullet-item">
                    <div class="bullet-feature">The 90-Day Discipline Blueprint</div>
                    <div class="bullet-benefit">Exact daily protocols, week by week, so you never wonder what to do next</div>
                    <div class="bullet-identity">You become the man with a proven system for growth</div>
                </div>
                
                <div class="bullet-item">
                    <div class="bullet-feature">24/7 Text Support</div>
                    <div class="bullet-benefit">When you want to quit at 6 AM, you can text me and I'll talk you through it</div>
                    <div class="bullet-identity">You become the man who pushes through when others give up</div>
                </div>
                
                <div class="bullet-item">
                    <div class="bullet-feature">Brotherhood Community Access</div>
                    <div class="bullet-benefit">Connect with other men on the same journey who won't let you make excuses</div>
                    <div class="bullet-identity">You become the man surrounded by strength, not weakness</div>
                </div>
                
                <div class="bullet-item">
                    <div class="bullet-feature">Emergency Breakthrough Sessions</div>
                    <div class="bullet-benefit">When life hits hard and you need immediate support, you get it</div>
                    <div class="bullet-identity">You become the man who never fights his battles alone</div>
                </div>
            </div>
            
            <p>Compare this to what you've tried before:</p>
            
            <p>❌ Self-help books that inspire you for a day then collect dust</p>
            <p>❌ YouTube videos that give you pieces but no complete system</p>
            <p>❌ Gym memberships you abandon when motivation dies</p>
            <p>❌ Apps and tools that work until life gets hard</p>
            
            <p class="emphasis">✅ Personal coaching that keeps you accountable when you want to quit</p>
            <p class="emphasis">✅ A complete system that works even when you don't feel motivated</p>
            <p class="emphasis">✅ A brotherhood of men who refuse to let you stay weak</p>
        </div>
    </section>

    <!-- OFFER STRUCTURE -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">Your <span>Transformation</span> Starts Now</h2>
            
            <p class="large-text">Here's what's going to happen...</p>
            
            <p>You're going to book a strategy call with me. We're going to talk about where you are, where you want to be, and exactly how to get there.</p>
            
            <p>If you're a good fit for the program, I'll extend an invitation to join.</p>
            
            <p>If you're not ready or not serious, I'll tell you that too. I only work with men who are committed to changing their lives.</p>
            
            <p class="emphasis">This isn't for everyone:</p>
            
            <p>❌ If you're looking for a quick fix or magic pill</p>
            <p>❌ If you want someone to coddle you and tell you it's okay to be weak</p>
            <p>❌ If you're not willing to be uncomfortable for 90 days</p>
            
            <p>✅ If you're tired of being weak and ready to do something about it</p>
            <p>✅ If you want a proven system and personal coaching</p>
            <p>✅ If you're willing to invest in becoming the man you're meant to be</p>
            
            <p class="large-text">My guarantee is simple:</p>
            
            <p>Follow the system exactly as outlined for 90 days. Show up to every call. Do the work even when you don't feel like it.</p>
            
            <p>If you're not a completely different man at the end of 90 days, I'll work with you for free until you are.</p>
            
            <p class="emphasis">But you have to start TODAY.</p>
            
            <p>Every day you wait is another day you choose weakness over strength.</p>
            
            <div class="stats-box">
                <span class="stat-number">12</span>
                <p class="stat-label">Spots Available This Month</p>
            </div>
            
            <a href="#strategy-call" class="cta-button">Book Your Strategy Call</a>
        </div>
    </section>

    <!-- FAQ SECTION -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">What Serious Men Are <span>Asking</span></h2>
            
            <div class="faq-item">
                <div class="faq-question">Q: "How much does the program cost?"</div>
                <div class="faq-answer">A: We'll discuss investment on the strategy call after I understand your situation and goals. This isn't a commodity - it's a complete transformation system with personal coaching. The men who join understand the value of changing their entire life trajectory.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What if I don't have time for weekly calls?"</div>
                <div class="faq-answer">A: If you don't have 60 minutes per week to invest in becoming the man you want to be, then you're not ready for this program. The men who get results prioritize their transformation over their comfort.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "Will this work if I've failed at discipline before?"</div>
                <div class="faq-answer">A: That's exactly why you need this. You've been trying to do it alone with no system and no accountability. This gives you both, plus someone who's walked this path and knows exactly where you'll want to quit.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What makes this different from other coaching programs?"</div>
                <div class="faq-answer">A: Most coaches give you information and hope you figure it out. I give you the exact system that built my discipline, plus personal coaching to make sure you actually implement it. Plus, I've been where you are. I know what it feels like to be weak and comfortable and disgusted with yourself.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What if I'm not ready to commit to 90 days?"</div>
                <div class="faq-answer">A: Then you're not ready to change your life. Real transformation doesn't happen in 7 days or 30 days. It happens when you commit to becoming a different man, regardless of how long it takes.</div>
            </div>
            
            <p class="large-text">Stop asking questions. Start taking action.</p>
            
            <a href="#final-call" class="cta-button">Book Your Call Right Now</a>
        </div>
    </section>

    <!-- Final CTA Section -->
    <section class="section" style="background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%); border: none;">
        <div class="container" style="text-align: center;">
            <h2 class="section-title">90 Days From Now, You'll Either Be the <span>Same Man</span>... Or <span>Unbreakable</span></h2>
            
            <p class="large-text">You have a choice to make right now.</p>
            
            <p>You can close this page and go back to being comfortable. Back to hitting snooze. Back to making excuses. Back to being weak.</p>
            
            <p>Or you can book a call and start the process of becoming the man you've always known you could be.</p>
            
            <p class="emphasis">The man your future family will be proud of.</p>
            <p class="emphasis">The man other men look to for strength.</p>
            <p class="emphasis">The man who never settles for less than he deserves.</p>
            
            <p class="large-text">Which man do you choose to be?</p>
            
            <a href="#book-now" class="cta-button" style="font-size: 1.4rem; padding: 1.5rem 3rem;">BOOK YOUR STRATEGY CALL NOW</a>
            
            <p style="margin-top: 1rem; font-size: 0.9rem; color: #999;">Only 12 spots available this month. When they're gone, they're gone.</p>
        </div>
    </section>

</body>
</html>
