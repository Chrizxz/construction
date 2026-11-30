<script>
    import { onMount } from 'svelte';

    const slides = [
        {
            image: './imgs/slide1.jpg',
            title: 'Atnip Construction',
            subtitle: 'Building Dreams Since 1993',
            position: 'center 35%'  // Add custom position for each slide
        },
        {
            image: './imgs/slide2.jpg',
            title: 'Quality Craftsmanship',
            subtitle: 'Excellence in Every Detail',
            position: 'center 30%'
        },
        {
            image: './imgs/slide3.jpg',
            title: 'Custom Homes',
            subtitle: 'Your Vision, Our Expertise',
            position: 'center 35%'
        }
    ];

    let currentIndex = 0;
    let nextIndex = 0;
    let transitioning = false;
    let intervalId;
    let autoplayEnabled = true;
    let mounted = false;

    function stopAutoplay() {
        if (intervalId) {
            clearInterval(intervalId);
            autoplayEnabled = false;
        }
    }

    function nextSlide(manual = false) {
        if (transitioning) return;
        if (manual) stopAutoplay();
        transitioning = true;
        nextIndex = (currentIndex + 1) % slides.length;
        setTimeout(() => {
            currentIndex = nextIndex;
            transitioning = false;
        }, 500);
    } 

    onMount(() => {
        mounted = true;
        intervalId = setInterval(() => {
            if (autoplayEnabled) nextSlide(false);
        }, 4500);
        return () => clearInterval(intervalId);
    });
</script>

<div class="heroSection" class:visible={mounted}>
    <div class="slideContent current">
        <img 
            src={slides[currentIndex].image} 
            alt="Current slide"
            style="object-position: {slides[currentIndex].position}"
        >
        <div class="gradientOverlay"></div>
        <div class="textOverlay">
            <h1>{slides[currentIndex].title}</h1>
            <p>{slides[currentIndex].subtitle}</p>
            <div>
                <a href="/contact" class="btn">GET A FREE QUOTE</a>
                <a href="/projects" class="btn">VIEW OUR PROJECTS</a>
            </div>
        </div>
    </div>
    {#if transitioning}
        <div class="slideContent next">
            <img 
                src={slides[nextIndex].image} 
                alt="Next slide"
                style="object-position: {slides[nextIndex].position}"
            >
            <div class="gradientOverlay"></div>
            <div class="textOverlay">
                <h1>{slides[nextIndex].title}</h1>
                <p>{slides[nextIndex].subtitle}</p>
                <div>
                    <a href="/contact" class="btn">GET A FREE QUOTE</a>
                    <a href="/projects" class="btn">VIEW OUR PROJECTS</a>
                </div>
            </div>
        </div>
    {/if}
    <div class="headerInfo">
        <div class="headerInfoWrap">
            <div class="headerInfoItem">
                <h2>Since 1993</h2>
                <p>A Trusted Name in Construction</p>
            </div>
            <span></span>
            <div class="headerInfoItem">
                <h2>30+ Years</h2>
                <p>Of Professional Experience</p>
            </div>
            <span></span>
            <div class="headerInfoItem">
                <h2>100+ Projects</h2>
                <p>Completed with Excellence</p>
            </div>
            <span></span>
            <div class="headerInfoItem">
                <h2>Family Owned</h2>
                <p>Locally Based, Community Focused</p>
            </div>
        </div>
    </div>
    <div class="headerInfoMob">
        <div class="headerInfoMobWrap">
            <div class="headerInfoMobItem">
                <h2>Since 1993</h2>
                <p>A Trusted Name in Construction</p>
            </div>
            <span></span>
            <div class="headerInfoMobItem">
                <h2>30+ Years</h2>
                <p>Of Professional Experience</p>
            </div>
            <span></span>
            <div class="headerInfoMobItem">
                <h2>100+ Projects</h2>
                <p>Completed with Excellence</p>
            </div>
            <span></span>
            <div class="headerInfoMobItem">
                <h2>Family Owned</h2>
                <p>Locally Based, Community Focused</p>
            </div>
        </div>
    </div>
</div>

<style>
    * {
        --spacing: 5%;
    }
    .heroSection {
        width: 100vw;
        max-width: 1920px !important;
        max-height: 880px;
        height: calc(80vh - 80px); 
        position: relative;
        background-color: #1a1a1a;
        opacity: 0;
        transition: opacity .6s ease-in-out;
        margin: 0 auto;
    }

    .heroSection.visible {
        opacity: 1;
    }

    .slideContent {
        width: 100%;
        height: 100%;
        position: absolute;
        top: 0;
        left: 0;
    }

    .slideContent.current {
        opacity: 1;
        z-index: 1;
    }

    .slideContent.next {
        opacity: 0;
        z-index: 2;
        animation: fadeIn 0.5s ease-in-out forwards;
    }

    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }

    .slideContent img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }

    .gradientOverlay {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: linear-gradient(
            to left,
            /* #786e6e88 20%, */
            rgba(0, 0, 0, .1) 20%,
            rgba(0, 0, 0, .8) 100%
        );
        z-index: 1;
    }

    .textOverlay {
        position: absolute;
        bottom: 40%;
        left: var(--spacing);
        color: white;
        z-index: 3;
    }
    
    .textOverlay h1 {
        color: white;
        text-align: left;
    }

    .textOverlay p {
        font-size: 1.5rem;
        margin-top: .5rem;
        transform: translate(.3rem, .2rem);
    }

    .textOverlay div {
        margin-top: 1rem;
        display: flex;
        gap: 1rem;
        min-width: 228px;
    }

    .textOverlay .btn {
        display: inline-block;
        background: var(--main);
    }

    .textOverlay .btn:hover {
        background: var(--mainAlt);
    }

    :nth-child(2 of .btn) {
        background: none;
        outline: 2px solid white;
        outline-offset: -2px;
    }
    :nth-child(2 of .btn):hover {
        background: white;
        color: var(--txtB);
    }

    .headerInfo {
        bottom: -4rem;
        width: 100%;
        position: absolute;
        display: flex;
        justify-content: space-between;
        z-index: 5;
    }

    .headerInfo h2, .headerInfo p {
        margin: 0;
    }
    
    .headerInfoWrap {
        display: flex;
        justify-content: space-around;
        align-items: center;
        background-color: white;
        color: black;
        padding: 1.5rem 4rem;
        width: 70%;
        min-width: 300px;
        margin: 0 auto;
        text-align: center;
    }
    
    .headerInfoWrap:after {
        content: '';
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 70%;
        height: 100%;
        clip-path: inset(40% 0 0 0);
        background-color: rgba(0, 0, 0, 0.15);
        padding: 1.05rem 5rem;
        z-index: -1;
    }

    .headerInfoWrap span {
        border-left: 2px solid var(--mainAlt);
        margin: 0 1.7rem;
        height: 85%;
    }

    .headerInfoItem {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: .3rem;
    }

    .headerInfoMob {
        display: none;
    }

    @media only screen and (max-width: 1024px) {
        .heroSection {
            height: 70vh;
        }
        .headerInfo h2 {
            font-size: 1.6rem;
        }
        .headerInfo p {
            font-size: .8rem;
        }
    }

    @media only screen and (max-width: 768px) {
        .heroSection {
            margin-top: 5%;
            height: 90vh;
        }
        
        .textOverlay {
            text-align: center;
            left: 50%;
            transform: translate(-50%, 20%);
        }

        .textOverlay div {
            display: flex;
            flex-direction: column;
            gap: .8rem;
        }

        .textOverlay h1 {
            text-align: center;
            margin-bottom: 0rem;
        }
        
        .textOverlay p {
            transform: translate(0, 0);
        }
        
        .headerInfo {
            display: none !important;
        }

        .headerInfoMob h2 {
            font-size: 1rem !important;
        }
        .headerInfoMob p {
            font-size: .8rem !important;
        }
        
        .headerInfoMob {
            bottom: -8rem;
            width: 100%;
            position: absolute;
            display: flex;
            justify-content: space-between;
            z-index: 5;
        }

        .headerInfoMob h2, .headerInfoMob p {
            margin: 0;
        }
        
        .headerInfoMobWrap {
            display: grid;
            grid-template-columns: 1fr 1fr;
            grid-template-rows: 1fr 1fr;
            gap: 1.5rem;
            color: black;
            width: 60%;
            min-width: 150px;
            margin: 0 auto;
            background-color: white;
            padding: 1rem 10%;
            text-align: center;
        }
        
        .headerInfoMobWrap:after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 60%;
            height: 100%;
            clip-path: inset(40% 0 0 0);
            background-color: rgba(0, 0, 0, 0.15);
            padding: 2.2% 12%;
            z-index: -1;
        }

        .headerInfoMobWrap::before {
            content: "";
            position: absolute;
            inset: 2rem;
            background:
                linear-gradient(var(--mainAlt), var(--mainAlt)) center / 1px 100% no-repeat,
                linear-gradient(var(--mainAlt), var(--mainAlt)) center / 70% 1px no-repeat;
            pointer-events: none;
        }

        .headerInfoMobWrap span {
            display: none;
        }

        .headerInfoMobItem {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: .3rem;
            padding: 0.5rem 0;
        }

    }
</style>
