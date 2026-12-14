---
layout: page_vu
permalink: /blogcmrg/
title: Blog
description:
nav: false
nav_order: 6
page_icon:
---
<section class="vu-blogs-section">
    <div class="vu-blogs-container">

        <div class="vu-blogs-grid">

            <!-- BLOG 1 -->
            <article class="vu-blog-card">

                <div class="vu-blog-image">
                    <img
                        src="https://vidyashilp.edu.in/wp-content/uploads/2026/12/Policy-Hub_-From-Governance-to-Growth.png"
                        alt="Policy Hub - From Governance to Growth"
                        loading="lazy">
                </div>

                <div class="vu-blog-content">

                    <h3>India Needs to Deregulate Smart, Not Fast</h3>

                    <div class="vu-blog-date">
                        <i class="fa-regular fa-calendar-days"></i>
                        <span>By Prof. Roopa Madhav and Avi Singh Majithia</span>
                    </div>

                    <p>
                       In recent years, India has cut over 47,000 compliance requirements but no one checked which were worth keeping. Regulation in India has had a problem-solving approach when it comes to legislation...
                    </p>

                    <a href="https://cmrgvu.github.io/smartderegulation" class="vu-blog-btn">
                        Read More <span>&#8594;</span>
                    </a>

                </div>
            </article>


            <!-- BLOG 2 -->
            <article class="vu-blog-card">

                <div class="vu-blog-image">
                    <img
                        src="https://vidyashilp.edu.in/wp-content/uploads/2026/12/Choosing-the-Better-Path_-Behavioral-Nudges.png"
                        alt="Choosing the Better Path - Behavioral Nudges"
                        loading="lazy">
                </div>

                <div class="vu-blog-content">

                    <h3>Becoming Choice Architects: The Power of the Nudge in Policy Making (2025)</h3>

                    <div class="vu-blog-date">
                        <i class="fa-regular fa-calendar-days"></i>
                  <span>By P.G. Babu, Roopa Madhav, Avi Singh Majithia</span>


                    </div>

                    <p>
                        What began as a guide to healthy eating- the USDA’s iconic food pyramid- ended up only confusing the people it was trying to help. The U.S. Department of Agriculture (USDA) created it in 1992...
                    </p>

                    <a href="https://cmrgvu.github.io/becomingchoice/" class="vu-blog-btn">
                        Read More <span>&#8594;</span>
                    </a>

                </div>
            </article>

        </div>

    </div>
</section>


<style>

/* =================================
   BLOG SECTION - BASE
================================= */

.vu-blogs-section,
.vu-blogs-section * {
    box-sizing: border-box !important;
}

.vu-blogs-section {
    width: 100% !important;
    padding: 40px 0 !important;
    background: #f7f8fa;
    overflow: hidden;
}

.vu-blogs-container {
    width: 92% !important;
    max-width: 1740px !important;
    margin: 0 auto !important;
    padding: 0 !important;
}

/* =================================
   GRID
================================= */

.vu-blogs-grid {
    display: grid !important;
    grid-template-columns: repeat(3, minmax(0, 1fr)) !important;
    gap: 32px !important;
    width: 100% !important;
    align-items: stretch !important;
}

/* =================================
   CARD
================================= */

.vu-blogs-section .vu-blog-card {
    width: 100% !important;
    min-width: 0 !important;
    max-width: 100% !important;
    margin: 0 !important;
    padding: 0 !important;
    background: #fff;
    display: flex !important;
    flex-direction: column !important;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    overflow: hidden;
}

/* =================================
   IMAGE
================================= */

.vu-blogs-section .vu-blog-image {
    width: 100% !important;
    height: auto !important;
    aspect-ratio: 16 / 9;
    overflow: hidden;
    flex-shrink: 0;
}

.vu-blogs-section .vu-blog-image img {
    display: block !important;
    width: 100% !important;
    height: 100% !important;
    max-width: 100% !important;
    object-fit: cover !important;
    object-position: center;
    margin: 0 !important;
    padding: 0 !important;
}

/* =================================
   CONTENT
================================= */

.vu-blogs-section .vu-blog-content {
    width: 100% !important;
    padding: 25px 28px 0 !important;
    display: flex !important;
    flex-direction: column !important;
    flex-grow: 1 !important;
    min-width: 0;
}

/* TITLE */

.vu-blogs-section .vu-blog-content h3 {
    color: #a51f3b !important;
    font-size: clamp(20px, 1.6vw, 29px) !important;
    font-weight: 700 !important;
    line-height: 1.4 !important;
    margin: 0 0 25px !important;
    padding: 0 !important;
    min-height: 0 !important;
    overflow-wrap: anywhere;
}

/* DATE */

.vu-blogs-section .vu-blog-date {
    display: flex !important;
    align-items: center !important;
    flex-wrap: wrap !important;
    gap: 9px !important;
    color: #a51f3b !important;
    font-size: clamp(14px, 1.1vw, 20px) !important;
    font-style: italic;
    font-weight: 600;
    margin-bottom: 22px !important;
}

.vu-blogs-section .vu-blog-date i {
    font-size: 19px !important;
}

/* DESCRIPTION */

.vu-blogs-section .vu-blog-content p {
    color: #858c8e !important;
    font-size: clamp(15px, 1.15vw, 20px) !important;
    line-height: 1.7 !important;
    margin: 0 0 28px !important;
    padding: 0 !important;
    min-height: 0 !important;
    overflow-wrap: anywhere;
}

/* =================================
   BUTTON
================================= */

.vu-blogs-section .vu-blog-btn {
    display: inline-flex !important;
    align-items: center !important;
    justify-content: center !important;
    gap: 12px !important;
    width: fit-content !important;
    max-width: 100% !important;
    padding: 14px 25px !important;
    margin: auto 0 0 !important;

    background: #bd382b !important;
    color: #ffffff !important;
    border-radius: 8px !important;

    font-size: 18px !important;
    font-weight: 600 !important;
    text-decoration: none !important;
    white-space: nowrap !important;

    transition: all 0.3s ease;
}

.vu-blogs-section .vu-blog-btn:hover {
    background: #98232d !important;
    color: #fff !important;
}

.vu-blogs-section .vu-blog-btn span {
    font-size: 25px;
    line-height: 1;
    transition: transform 0.3s ease;
}

.vu-blogs-section .vu-blog-btn:hover span {
    transform: translateX(5px);
}

/* =================================
   LAPTOP
================================= */

@media screen and (max-width: 1200px) {

    .vu-blogs-grid {
        gap: 22px !important;
    }

    .vu-blogs-section .vu-blog-content {
        padding: 22px 20px 0 !important;
    }

}

/* =================================
   TABLET
================================= */

@media screen and (max-width: 991px) {

    .vu-blogs-container {
        width: 94% !important;
    }

    .vu-blogs-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr)) !important;
        gap: 22px !important;
    }

    .vu-blogs-section .vu-blog-content h3 {
        font-size: 23px !important;
    }

    .vu-blogs-section .vu-blog-content p {
        font-size: 17px !important;
    }

}

/* =================================
   MOBILE
================================= */

@media screen and (max-width: 767px) {

    .vu-blogs-section {
        padding: 25px 0 !important;
    }

    .vu-blogs-container {
        width: 92% !important;
        max-width: 100% !important;
    }

    .vu-blogs-grid {
        display: grid !important;
        grid-template-columns: minmax(0, 1fr) !important;
        gap: 25px !important;
    }

    .vu-blogs-section .vu-blog-card {
        width: 100% !important;
        max-width: 100% !important;
    }

    .vu-blogs-section .vu-blog-image {
        width: 100% !important;
        aspect-ratio: 16 / 9 !important;
        height: auto !important;
    }

    .vu-blogs-section .vu-blog-content {
        padding: 20px 18px 22px !important;
    }

    .vu-blogs-section .vu-blog-content h3 {
        font-size: 22px !important;
        line-height: 1.4 !important;
        margin-bottom: 18px !important;
    }

    .vu-blogs-section .vu-blog-date {
        font-size: 15px !important;
        margin-bottom: 16px !important;
        gap: 8px !important;
    }

    .vu-blogs-section .vu-blog-date i {
        font-size: 17px !important;
    }

    .vu-blogs-section .vu-blog-content p {
        font-size: 16px !important;
        line-height: 1.65 !important;
        margin-bottom: 22px !important;
    }

    .vu-blogs-section .vu-blog-btn {
        font-size: 16px !important;
        padding: 13px 20px !important;
    }

}

/* =================================
   SMALL MOBILE
================================= */

@media screen and (max-width: 380px) {

    .vu-blogs-container {
        width: 94% !important;
    }

    .vu-blogs-section .vu-blog-content {
        padding: 17px 15px 20px !important;
    }

    .vu-blogs-section .vu-blog-content h3 {
        font-size: 20px !important;
    }

    .vu-blogs-section .vu-blog-content p {
        font-size: 15px !important;
    }

}

</style>
