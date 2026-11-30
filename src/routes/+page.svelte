<title>Atnip Construction</title>

<script>
    import './page.css';
    import HeroSlideshow from '$lib/components/HeroSlideshow.svelte';
    import QuoteForm from '$lib/components/QuoteForm.svelte';
</script>
  
<HeroSlideshow/>
<div class="page">
    <section id="whoweare" class="sec1">
        <div class="sec1_L">
            <h1>Who we are.</h1>
            <b>Crafting Your Vision</b>
            <p1>
                We are a company that believes in turning your vision into reality through craftsmanship that speaks quality and care. From custom 
                homes to industrial projects, we like to approach each build with a strong dedication to precision, and a solid commitment to exceeding your 
                expectations.
            </p1>
            <b>Creating Lasting Quality</b>
            <p1>
                Our family ensures that every detail reflects each unique need, creating spaces that are both functional and long-lasting. 
                By choosing Atnip Construction, you are choosing a partner who brings passion and dependability to every project. At the end of the day, 
                our focus is on building lasting relationships and enduring structures.
            </p1>
        </div>
        <div class="sec1_R">
            <div></div>
        </div>
    </section>
    
    <section id="ourvalues" class="sec2">
        <div class="sec2_bg"></div>
        <div class="sec2_wrap">
            <div class="sec2_T">
                <h1>Our Core Values.</h1>
                <p1>
                    A strong foundation is built from more than concrete and steel. It's also grounded in the principles that guide every step of the job. 
                    Our commitment to excellence is reflected in the core values we uphold, helping us shape every project with integrity, purpose, and care:
                </p1>
            </div>
            <div class="sec2_B">
                <div class="sec2_item">
                    <i class="fa-solid fa-handshake"></i>
                    <p1>We provide accurate estimates and honest communication throughout the project.</p1>
                </div>
                <div class="sec2_item">
                    <i class="fa-solid fa-stopwatch"></i>
                    <p1>We complete projects efficiently without compromising on quality.</p1>
                </div>
                <div class="sec2_item">
                    <i class="fa-solid fa-eye"></i>
                    <p1>We keep clients informed at every stage of the construction process.</p1>
                </div>
            </div>
        </div>
            
    </section>

    <section id="trust" class="sec3">
        <div class="sec3_bg"></div>
        <div class="sec3_wrap">
            <h1>Building With Trust.</h1>
            <p1>
                <!-- With over 45 years of personal experience and 30 years as a trusted company, we bring unparalleled
                expertise and dedication to every project. -->
                With more than 45 years of personal experience and three decades of success as a trusted company, we've 
                built a reputation for delivering quality, reliability, and a deep commitment to our clients. Our long-standing 
                presence in the industry reflects not only our expertise but also the strong relationships we've developed and 
                the pride we take in every project we undertake.
            </p1>
        </div>
    </section>

    <section id="connect" class="sec4">
        <div class="sec4_bg"></div>
        <div class="sec4_wrap">
            <h1>Ready to Work with Us?</h1>
            <p1>
                Whether you have a question, need a quote, or want to discuss your ideas, 
                we're here to help. Reach out to us today and let's build something great together.
            </p1>
            <div class="sec4_form">
                <div class="sec4_formWrap">
                    <QuoteForm />
                </div>
                <div class="sec4_call">
                    <span>CALL US</span>
                    <a href="tel:+13078994988">(307) 899-4988</a>
                </div>
            </div>
        </div>
    </section>
</div>
