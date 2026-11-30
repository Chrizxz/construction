<title>Contact | Atnip</title>

<script>
    import '$css/global.css';
    import './page.css';
    import QuoteForm from '$lib/components/QuoteForm.svelte';
</script>

<div class="page contactPage">
    <div class="contactParent">
        <div class="contactBg"></div>
        <div class="contactChild">
            <div class="contactHero"></div>
            <div class="contactInfo">
                <h1>Let's Get in Touch</h1>
                <p1 class="contactDesc">
                    We'd love to hear from you! Whether you're interested in starting a new project, have questions about our services, or just want to say hello, feel free to reach out.
                </p1>
                <div class="contactDetails">
                    <div>
                        <span>EMAIL</span>
                        <p1><a href="mailto:jim@atnipconstruction.com"> jim@atnipconstruction.com</a></p1>
                    </div>
                    <div>   
                        <span>PHONE</span>
                        <p1><a href="tel:+13078994988"> (307) 899-4988</a></p1>
                    </div>
                </div>
                <div class="contactQuote">
                    <QuoteForm contact/>
                </div>
            </div>
        </div>
    </div>
</div>