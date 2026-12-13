---
layout: page
title: Sustainability & Ethics
permalink: /sustainability/
---

AI is not weightless. It runs on data centers that use huge amounts of water and electricity, on minerals mined around the world, and on human labor that is often hidden. This page collects what I learned about AI's environmental cost, what I did to reduce the footprint of this website, and the ethical choices behind how I built it.

## What I Learned from the Readings

Kate Crawford's *Atlas of AI* argues that AI is an industry of extraction, not a "cloud." It depends on lithium, cobalt and other minerals, on enormous amounts of energy and water, and on low-paid workers who label data and moderate content. Her point that the costs land far away from the people who benefit showed up in almost every Make I did. My map (Make 6) and network (Make 7) traced minerals from the Democratic Republic of the Congo and Chile to the companies that profit from them. My infographic (Make 10) looked at who does the dangerous mining work. My water project (Make 11) showed that most of the data centers I mapped sit in places already short on water.

Crawford also points out that companies make these costs hard to see. I ran into that directly: data center water use was the hardest information to find, and in Oregon the public only learned how much water Google used after journalists fought for the records.

## My Research: The Water Cost of Data Centers

My project investigated how much water AI and cloud data centers use to keep their servers cool, and where that water is coming from. I found that the amounts are massive. Google’s data centers used about 6.1 billion gallons in 2023, roughly 16.7 million gallons a day. Microsoft’s global water use jumped nearly 34% from 2021 to 2022, to nearly 1.7 billion gallons, as AI started to grow rapidly.

The most important finding is where these facilities are built. Six of the eight sites we mapped are in regions facing drought or water stress. Data centers are often placed where land and power are cheap, and water often comes second. This has real effects on communities. Residents in Chile and Uruguay protested Google’s plans during record droughts. In Queretaro, Mexico, families receive water only every few days, and data centers still get water rights. In Iowa and Oregon, the public only learned how much water data centers were using after journalists pushed for the records.

Overall, my findings show that the cloud has a serious impact on our environment. Every aspect of AI has a physical cost, and that often falls on people and places that cannot afford it.

You can explore the data on my interactive page, [The Water Cost of the Cloud]({{ site.baseurl }}/water/), or read the full project on my [Make 11 page]({{ site.baseurl }}/makes/week12.html).

## Who Is Responsible?

Individuals can use AI more intentionally. That means batching questions into one prompt rather than sending dozens of short ones. People need to use a regular search engine, or classic textbooks for simple lookups, rather than using AI to get an answer to every question they have. People can also pay attention to which companies are transparent about their water use and support the ones that are. Residents in Arizona, Chile, and Uruguay have begun to speak out at public meetings, bringing more attention to water use, which I believe will begin to happen more around the world.

The biggest problems cannot be solved by individual users. One person cutting back barely changes a data center that uses millions of gallons a day. The real changes must happen by the companies and the governments. They can control stuff such as where these data centers are built, how they are cooled, their transparency, and creating water rights.

The main responsibility falls on these major tech companies like Google, Microsoft, and Meta, which decide where to build and how to cool their servers. Governments share it, because they approve permits, offer tax breaks, and set their water rules. Users like me and the rest of my classmates have a smaller responsibility, which is to use AI thoughtfully and to push for more accountability.

## What I Did to Reduce This Site's Footprint

- **Compressed my images.** My largest images were PNG files of up to 2.8 MB each. I converted the biggest ones (my comic, map, infographic and newspaper) to compressed JPEGs, shrank my AI-generated campus images, and stopped publishing old images the site no longer used. The images on my site went from about **10 MB to about 2.8 MB**, roughly **73% less data** for every visitor who loads them.
- **No trackers or ads.** My site does not use analytics, tracking scripts or advertising, so visitors' browsers aren't loading extra code or sending data to other companies.
- **Few embeds.** Most pages are plain text and images. The only page that loads outside code is my interactive water map, which needs a map library and map tiles to work.
- **A simple, static site.** GitHub Pages serves ready-made pages instead of running a server or database for every visit.

## Ethics on This Site

- **Attribution:** every Make ends with an Attribution section listing the tools I used and what AI generated, and my [How I Use AI]({{ site.baseurl }}/how-i-use-ai/) page explains my process in more detail.
- **Credit to sources:** I cite the reporters, researchers and organizations whose work my projects depend on, many of whom had to fight to make hidden information public.
- **Honest numbers:** where a figure is an estimate or a company's planned use, I label it that way, so I don't make data look more certain than it is.
- **Accessibility:** I wrote alt text for my images and checked color contrast so more people can use the site. See my [Accessibility]({{ site.baseurl }}/accessibility/) page.

## Sources

For this project, I used a mix of secondary sources such as news articles and investigative reports from national outlets like the AP, Fortune, The Guardian, and Thomson Reuters Foundation’s Context. I also used reports on primary data such as company environmental reports, government permits, court rulings, and public water records, which allowed me to track how much water data centers use and how local communities are responding.

The Cool Down, on Google's Iowa and Nebraska water use

[Data Center Dynamics, "We now know how much water Google's Oregon data centers use"](https://www.datacenterdynamics.com/en/news/we-now-know-how-much-water-googles-oregon-data-centers-use-after-city-drops-lawsuit-against-journalists/)

Fortune / Associated Press, "AI and ChatGPT usage fuels spike in Microsoft water consumption" (2023)

[Data Center Dynamics, "Huge data center moves forward in Mesa despite Arizona water concerns"](https://datacenterdynamics.com/en/news/huge-data-center-moves-forward-in-mesa-despite-arizona-water-concerns)

[Data Center Dynamics, "Chile partially reverses Google data center permit over water use concerns" (2024)](https://datacenterdynamics.com/en/news/chile-partially-reverses-google-data-center-permit-over-water-use-concerns)

[Baxtel / The Guardian, "Google's data center plans in Uruguay spark outrage" (2023)](https://baxtel.com/news/google-s-data-center-plans-in-uruguay-spark-outrage-as-country-faces-water-crisis)

[Context (Thomson Reuters Foundation), "Thirsty data centres spring up in water-poor Mexican town" (2024)](https://www.context.news/ai/thirsty-data-centres-spring-up-in-water-poor-mexican-town)

[The Olive Press, "Meta's planned data centre for Toledo town will require 660 million litres of water a year" (2023)](https://www.theolivepress.es/spain-news/2023/05/10/metas-planned-data-centre-for-toledo-town-will-require-660-million-litres-of-water-a-year/)

[Quartz, on Google's 2023 water use (6.1 billion gallons)](https://qz.com/google-data-center-consume-water-energy-climate-change-1851760734)

- Crawford, Kate. *Atlas of AI: Power, Politics, and the Planetary Costs of Artificial Intelligence.* Yale University Press, 2021.
