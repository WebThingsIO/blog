---
layout: post.njk
title: "Shutting Down WebThings"
slug: "After ten years, the WebThings project will be shutting down."
date: 2026-12-14
author: "Ben Francis"
authorUrl: "https://tola.me.uk"
permalink: "2026/12/14/shutting-down-webthings/"
tags: post
featuredImage: "webthings_team.jpg"
---

Hi, I'm Ben, the Founder of [WebThings](https://webthings.io/).

After ten years of maintaining the WebThings open source project I'm writing this post to let the community know that I will soon be taking up new full time employment, which will unfortunately mean I no longer have the time needed to continue maintaining WebThings.

## The Journey

"Project Things" started as an [experiment](https://hacks.mozilla.org/2017/06/building-the-web-of-things/) at Mozilla in 2017 to build an IoT platform based on emerging [W3C Web of Things](https://www.w3.org/WoT/) standards. [WebThings Gateway](https://webthings.io/gateway/) then grew into a software distribution for building your own private smart home using a Raspberry Pi, which has run thousands of smart homes around the world and was translated into 34 spoken languages.

<figure>
  <img src="../../../../images/webthings_team.jpg" alt="WebThings team" style="width: 100%; max-width: 800px">
  <figcaption>The WebThings team at Mozilla (minus Mike)</figcaption>
</figure>

When Mozilla decided to shut down the Emerging Technologies department in 2020 I got together with some ex-colleagues to [spin WebThings out as an independent open source project](https://webthings.io/blog/2020/12/03/flying-the-nest/), stewarded by my startup, [Krellian](https://krellian.com/).

Under this stewardship we released WebThings Gateway [1.0](https://webthings.io/blog/2020/12/03/flying-the-nest/), [1.1](https://webthings.io/blog/2023/01/05/webthings-gateway-1.1/), [2.0](https://webthings.io/blog/2025/12/19/webthings-gateway-2.0/) and [2.1](https://webthings.io/blog/2026/11/17/webthings-gateway-2.1/) and actually achieved most of the [goals](https://medium.com/krellian/introducing-the-webthings-iot-platform-9fe4f97c0c72) I set out for WebThings six years ago:

1. **W3C Compliance** - made WebThings Gateway compliant with the W3C [WoT Thing Description](https://www.w3.org/TR/wot-thing-description/), [WoT Discovery](https://www.w3.org/TR/wot-discovery/) and [WoT Profiles](https://www.w3.org/TR/wot-profile/) standards it contributed to shaping, and incubated the [Web Thing Protocol](https://w3c.github.io/web-thing-protocol/) specification to the point of also being accepted as a [deliverable](https://www.w3.org/2026/09/wot-wg-2026.html#tentative-deliverables) in the WoT Working Group - on a path to becoming a formal standard.
2. **Production Gateway OS** - Ported WebThings Gateway to Ubuntu Core and balenaOS - production quality IoT operating systems with a smaller footprint, wider hardware compatibility and better security - through containerisation and automatic OS updates.
3. **WebThings Controller** - Prototyped a [web app runtime](https://github.com/WebThingsIO/shell) for running web applications on a touch screen control panel.
4. **WebThings App** - Built the beginnings of a general purpose WoT Consumer (Web of Things browser) app for [mobile](https://github.com/WebThingsIO/android-app) and [desktop](https://github.com/WebThingsIO/desktop-app).
5. **WebThings Cloud** - Built a [cloud service](https://krellian.com/cloud/) for monitoring devices across multiple buildings and providing real-time building analytics.

<figure>
  <img src="../../../../images/floorplan.png" alt="WebThings Gateway floorplan" style="width: 100%; max-width: 800px">
  <figcaption>WebThings Gateway 1.0</figcaption>
</figure>

Through [Krellian](https://krellian.com/) I also worked on applying this technology to helping businesses meet their net zero targets, and brought a commercial IoT [hub](https://krellian.com/hub/) and [cloud service](https://krellian.com/cloud/) to market.

<figure>
  <img src="../../../../images/krellian_hub.png" alt="A hub with a black metal case featuring cooling fins and external antennas" style="width: 100%; max-width: 500px; display: block; margin: 0 auto;">
  <figcaption>Krellian Hub</figcaption>
</figure>

<figure>
  <img src="../../../../images/krellian_cloud.png" alt="A screenshot of Krellian Cloud showing a grid of icons representing connected devices" style="width: 100%; max-width: 800px">
  <figcaption>Krellian Cloud</figcaption>
</figure>

Whilst this entirely bootstrapped business has managed to keep the WebThings project running for another six years beyond Mozilla, and has generated some revenue, it has not been the commercial success I hoped it could be, and has only sporadically paid me any kind of salary. There are lots of reasons for that, some within my control and some not, but that is a story for another day once I've had time to properly reflect on my seven year startup journey.

## Decline

The truth is that since being spun out of Mozilla the number of active users of WebThings has steadily declined, as have the number of community contributions. In hindsight there may have been things I could have done differently to keep that community growing, and I have learnt a huge amount about both business and community management through the experience.

As things stand unfortunately I think that without Krellian's ongoing stewardship the community does not have the momentum or resources to continue on its own. WebThings consists of over 100 GitHub repositories, around 12 servers (including public authoritative DNS servers which get a lot of abuse), and various back end services and automations which require ongoing maintenance. It really needs multiple people working full time to maintain properly.

I have also noticed that with the increase in the use of LLMs for "security research" there has been an increase in the number of private security bug reports and speculative "bounty hunters", but a decrease in the number of open source contributors willing to contribute patches. At a time when advances in AI are threatening the basic assumptions the Internet is built on (such as the [cryptography](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken) many components of WebThings rely on to keep connected devices secure), it therefore doesn't feel responsible to keep trying to maintain the project on a shoestring - especially when the nature of its use in people's homes has the potential to expose end users to a lot of risk.

Tim Hellhake and I (the top-level [module owners](https://github.com/WebThingsIO/wiki/wiki/Modules)) have therefore agreed to shut down the project.

I am not currently considering the possibility of transferring the WebThings project to another legal entity. The last time we did that it involved three months of nearly full time work by a group of 3+ people and I don't have the capacity or desire to do it again. The name "WebThings" will remain a registered trademark of Krellian Ltd., which will become a dormant company for the time being. All of the GitHub repositories will be archived but kept online, and the back end infrastructure will eventually be shut down.

However, in the spirit of open source software I strongly encourage anyone who wants to continue the project to fork it and do interesting new things with it. I just ask that you not use the "WebThings" name, to avoid any confusion about its origin or competing visions for what it should become. Please do feel free to fork any of the repositories and do whatever you want with them, just call it something else.

## What does this mean for my gateway?

The first important thing to say is that your existing gateways will not stop working. The great thing about self-hosted software is that if the organisation behind it disappears, it doesn't immediately drop offline. The code remains open source, so you can build it and modify it however you see fit, and gateways will remain fully accessible via your local network.

However, your gateway will stop receiving automatic software updates, including security patches, and all the back end services will eventually be shut down. At that point it will no longer be possible to install new add-ons from the current add-ons directory via the web interface (though it will still be possible to manually install add-ons by downloading them from GitHub or elsewhere).

Importantly the free webthings.io remote access service (which is the most expensive part to run) will stop working, but it is possible to configure your own custom domain to access your gateway over the Internet, or potentially replace the remote access service with an alternative like [pagekite.net](https://pagekite.net/) (which the current service is based on) or [Tailscale](https://tailscale.com/).

The date I am targeting for shutting down the back end services is **14th March 2027**.

## What's Next?

I'm going to be taking a while to wind down the WebThings project and my company, and getting up to speed in my new job - which I expect to take up the vast majority of my time.

I hope to eventually also find time for a side project working on my career-long ambition of building an open source [web-based operating system](https://webian.org).

Meanwhile, if you are looking for a replacement for WebThings Gateway for your smart home, I hear [Home Assistant](https://www.home-assistant.io/) is quite good...

## Legacy

The thing I'm actually most proud of from the WebThings project is its contributions to the standardisation of the [W3C Web of Things](https://www.w3.org/WoT/) over the last decade. The WebThings project truly has helped shape those royalty free international standards, which are a legacy that will exist far beyond the project.

I hope to continue to work on the [Web Thing Protocol](https://w3c.github.io/web-thing-protocol/) (through the [Web Thing Protocol Community Group](https://www.w3.org/community/web-thing-protocol/)), which will form a [key](https://github.com/webianproject/webthing) [part](https://github.com/webianproject/core-services) of the web-based operating system I plan to build.

## Thank You

Lastly, I want to take a moment to say an enormous thank you to the thousands of users and hundreds of contributors who have participated in the WebThings project over the years. In particular to [Michael Stegeman](https://www.linkedin.com/in/mrstegeman/) and [David Bryant](https://www.linkedin.com/in/davidjulianbryant/) who helped transition it out of Mozilla, and [Tim Hellhake](https://www.linkedin.com/in/tim-hellhake/) who has helped run the project beyond Mozilla. Also a big thank you to our sponsors [AWS](https://aws.amazon.com) and [Docker](https://www.docker.com/) who have contributed significant computing resources.

I'm truly grateful for everything you have all done. After the way that the [Firefox OS](https://tola.me.uk/blog/2017/03/03/the-story-of-firefox-os/) project ended I desperately wanted WebThings to have a life beyond Mozilla, and it did. Four years at Mozilla, then six years outside of it. That was only possible because of all of you. Sadly I think the project has now run its course and it deserves to be given a definitive ending, rather than just fading into obscurity.

But remember, open source projects never really die, they just become something else...

If you have any questions, feel free to [reach out to me directly](https://tola.me.uk/contact/), or share your thoughts on the [forum](https://discourse.mozilla.org/c/iot).

*"Keep on rockin' the free web!"* --Potch