# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: arimacContactUs.spec.js >> Arimac Contact Us Form Submission
- Location: tests/arimacContactUs.spec.js:3:5

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.selectOption: Test timeout of 30000ms exceeded.
Call log:
  - waiting for locator('select')
    - locator resolved to <select name="select-720" aria-required="true" aria-invalid="false" class="wpcf7-form-control wpcf7-select wpcf7-validates-as-required">…</select>
  - attempting select option action
    2 × waiting for element to be visible and enabled
      - did not find some options
    - retrying select option action
    - waiting 20ms
    2 × waiting for element to be visible and enabled
      - did not find some options
    - retrying select option action
      - waiting 100ms
    52 × waiting for element to be visible and enabled
       - did not find some options
     - retrying select option action
       - waiting 500ms

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - region "We value your privacy" [ref=e2]:
    - generic [ref=e4]:
      - heading "We value your privacy" [level=2] [ref=e5]
      - generic [ref=e6]:
        - paragraph [ref=e8]: We use cookies to enhance your browsing experience, serve personalised ads or content, and analyse our traffic. By clicking "Accept All", you consent to our use of cookies.
        - generic [ref=e9]:
          - button "Customise" [ref=e10] [cursor=pointer]
          - button "Reject All" [ref=e11] [cursor=pointer]
          - button "Accept All" [ref=e12] [cursor=pointer]
  - banner [ref=e13]:
    - generic [ref=e15]:
      - link "arimac Logo" [ref=e16] [cursor=pointer]:
        - /url: /
        - img "arimac Logo" [ref=e17]
      - list [ref=e19]:
        - listitem [ref=e20]:
          - link "Services" [ref=e21] [cursor=pointer]:
            - /url: "#"
            - text: Services
            - generic [ref=e22]: 
        - listitem [ref=e23]:
          - link "Solutions" [ref=e24] [cursor=pointer]:
            - /url: "#"
            - text: Solutions
            - generic [ref=e25]: 
        - listitem [ref=e26]:
          - link "Consultancy" [ref=e27] [cursor=pointer]:
            - /url: https://arimac-web-2026.arimac.tech/consultancy/
        - listitem [ref=e28]:
          - link "Creative Studio" [ref=e29] [cursor=pointer]:
            - /url: https://arimac-web-2026.arimac.tech/creative-studio/
        - listitem [ref=e30]:
          - link "Case Studies" [ref=e31] [cursor=pointer]:
            - /url: "#"
            - text: Case Studies
            - generic [ref=e32]: 
        - listitem [ref=e33]:
          - link "Company" [ref=e34] [cursor=pointer]:
            - /url: "#"
            - text: Company
            - generic [ref=e35]: 
      - generic [ref=e36]:
        - generic [ref=e37]:
          - button "Contact Sales"
        - button "Toggle theme" [ref=e39] [cursor=pointer]
  - main [ref=e42]:
    - generic [ref=e45]:
      - generic [ref=e46]:
        - generic [ref=e47]:
          - paragraph [ref=e48]: Global tech. Real impact.
          - paragraph [ref=e49]: Let's build what's next.
          - paragraph [ref=e50]: Arimac is not your typical tech partner. We are the force behind some of the world's most intelligent, immersive, and future-ready solutions. Whether you are scaling for growth, chasing innovation, or solving mission-critical challenges, we are here to engineer bold outcomes across industries.
        - generic [ref=e51]:
          - generic [ref=e52]:
            - heading "Global impact," [level=3] [ref=e53]
            - heading "measurable results." [level=3] [ref=e54]
          - generic [ref=e55]:
            - generic [ref=e56]:
              - generic [ref=e57]: 850+
              - generic [ref=e58]:
                - text: Digital solutions
                - text: delivered
            - generic [ref=e59]:
              - generic [ref=e60]: 15+
              - generic [ref=e61]: Years in the industry
            - generic [ref=e62]:
              - generic [ref=e63]: 90%
              - generic [ref=e64]:
                - text: Client retention &
                - text: referral rate
            - generic [ref=e65]:
              - generic [ref=e66]: 330Mn+
              - generic [ref=e67]: Digital lives touched
      - generic [ref=e70]:
        - generic [ref=e71]:
          - status
          - list
        - form "Contact form" [ref=e72]:
          - paragraph [ref=e78]:
            - textbox "Your Name *" [ref=e80]: Pasan Piyumal
          - paragraph [ref=e83]:
            - textbox "Business Email *" [ref=e85]: pasanpiyumal@example.com
          - paragraph [ref=e88]:
            - generic [ref=e90]:
              - combobox "Selected country" [ref=e92]:
                - generic [ref=e95]: United States +1
                - generic [ref=e97]: "+1"
              - textbox "Phone Number *" [active] [ref=e98]: 812-345-67
          - paragraph [ref=e101]:
            - combobox [ref=e103]:
              - option "Select area of interest *" [selected]
              - option "Fintech"
              - option "Telecom"
              - option "Aviation"
              - option "AI-Powered Automation"
              - option "Immersive Experiences"
              - option "Interactive Media"
              - option "Loyalty & Engagement"
          - paragraph [ref=e106]:
            - textbox "Your Message *" [ref=e108]
          - paragraph [ref=e110]:
            - generic [ref=e114]:
              - checkbox "I have read and understand the terms and conditions and privacy policy." [ref=e115] [cursor=pointer]
              - generic [ref=e116]:
                - text: I have read and understand the
                - link "terms and conditions" [ref=e117] [cursor=pointer]:
                  - /url: /terms-of-use/
                - text: and
                - link "privacy policy." [ref=e118] [cursor=pointer]:
                  - /url: /privacy-policy/
          - paragraph [ref=e119]:
            - button "Submit form" [ref=e120] [cursor=pointer]
    - generic [ref=e123]:
      - generic [ref=e125]:
        - heading "Let's build what's next, together." [level=2] [ref=e126]
        - generic [ref=e127]:
          - paragraph [ref=e128]: We're here to support your journey every step of the way, whether it's across continents or right around the corner.
          - paragraph [ref=e129]: Come say hello or find us at one of our global locations.
      - generic [ref=e130]:
        - generic [ref=e131]:
          - generic [ref=e132]:
            - img "Arimac Tech Hub flag" [ref=e134]
            - heading "Arimac Lanka (Pvt) Ltd" [level=3] [ref=e135]
          - generic [ref=e136]:
            - paragraph [ref=e137]: 6th Lane,
            - paragraph [ref=e138]: Colombo 00300,
            - paragraph [ref=e139]: Sri Lanka
          - link "Get Directions" [ref=e140] [cursor=pointer]:
            - /url: https://maps.app.goo.gl/4GvTeSV59c49HWEMA
            - generic [ref=e141]: Get Directions
            - img [ref=e142]
        - generic [ref=e145]:
          - generic [ref=e146]:
            - img "Arimac Digital Services flag" [ref=e148]
            - heading "Arimac Digital Services" [level=3] [ref=e149]
          - generic [ref=e150]:
            - paragraph [ref=e151]: No. 202-203, Pinnacle Sheikh,
            - paragraph [ref=e152]: Zayed Road, Al Barsha First,
            - paragraph [ref=e153]: Dubai, UAE.
          - link "Get Directions" [ref=e154] [cursor=pointer]:
            - /url: https://www.google.com/maps?q=Sheikh+Zayed+Road,+Al+Barsha+First,+Dubai,+UAE
            - generic [ref=e155]: Get Directions
            - img [ref=e156]
    - generic [ref=e161]:
      - generic [ref=e162]:
        - heading "Let's keep the conversation going." [level=1] [ref=e163]
        - heading "Insights. Innovation. Impact. Follow us across your favorite platforms and stay plugged in to what's next." [level=3] [ref=e164]
      - generic [ref=e165]:
        - link "Arimac on Facebook (opens in a new tab)" [ref=e166] [cursor=pointer]:
          - /url: https://www.facebook.com/TeamArimac/
        - link "Arimac on Instagram (opens in a new tab)" [ref=e167] [cursor=pointer]:
          - /url: https://www.instagram.com/arimac.digital/
        - link "Arimac on LinkedIn (opens in a new tab)" [ref=e168] [cursor=pointer]:
          - /url: https://www.linkedin.com/company/arimac/
        - link "Arimac on X (opens in a new tab)" [ref=e169] [cursor=pointer]:
          - /url: https://x.com/teamarimac
        - link "Arimac on YouTube (opens in a new tab)" [ref=e170] [cursor=pointer]:
          - /url: https://www.youtube.com/user/ArimacStudios
  - contentinfo [ref=e171]:
    - generic [ref=e174]:
      - generic [ref=e175]:
        - paragraph [ref=e176]: Solutions
        - list [ref=e178]:
          - listitem [ref=e179]:
            - link "Fintech" [ref=e180] [cursor=pointer]:
              - /url: https://thefinspace.io/
          - listitem [ref=e181]:
            - link "AI-Powered Automation" [ref=e182] [cursor=pointer]:
              - /url: https://agentos.ventures/
          - listitem [ref=e183]:
            - link "Interactive Media" [ref=e184] [cursor=pointer]:
              - /url: https://imi.games/
          - listitem [ref=e185]:
            - link "Telecom" [ref=e186] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/platform-play-arimac-telcospace/
          - listitem [ref=e187]:
            - link "Aviation" [ref=e188] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/platform-play-arimac-air-space/
          - listitem [ref=e189]:
            - link "Metamerse" [ref=e190] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/case-study/platform-play-arimac-metamerse/
          - listitem [ref=e191]:
            - link "Loyalty" [ref=e192] [cursor=pointer]:
              - /url: https://cxforge.com/
      - generic [ref=e193]:
        - paragraph [ref=e194]: Services
        - list [ref=e196]:
          - listitem [ref=e197]:
            - link "AI & Automation Service" [ref=e198] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/ai-automation-service/
          - listitem [ref=e199]:
            - link "Deep Tech" [ref=e200] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/deep-tech/
          - listitem [ref=e201]:
            - link "Cloud Infrastructure" [ref=e202] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/cloud-infrastructure/
          - listitem [ref=e203]:
            - link "Data Analytics & Insights" [ref=e204] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/data-analytics-insights/
          - listitem [ref=e205]:
            - link "Digital Marketing and Brand Experience" [ref=e206] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/digital-marketing-and-brand-experience/
          - listitem [ref=e207]:
            - link "Design Anthropology" [ref=e208] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/design-anthropology/
          - listitem [ref=e209]:
            - link "Mobile Application Development" [ref=e210] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/mobile-application-development/
          - listitem [ref=e211]:
            - link "Immersive Computing" [ref=e212] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/immersive-computing/
          - listitem [ref=e213]:
            - link "Product Innovation & Experience Design" [ref=e214] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/product-innovation-experience-design/
          - listitem [ref=e215]:
            - link "Strategy & Consulting" [ref=e216] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/strategy-consulting/
          - listitem [ref=e217]:
            - link "Software Engineering & Development" [ref=e218] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/software-engineering-development/
          - listitem [ref=e219]:
            - link "Robotics" [ref=e220] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/robotics/
      - generic [ref=e221]:
        - paragraph [ref=e222]: Consultancy
        - list [ref=e224]:
          - listitem [ref=e225]:
            - link "Design Consultancy" [ref=e226] [cursor=pointer]:
              - /url: https://arimac.digital/consultancy/#design-consultancy
          - listitem [ref=e227]:
            - link "Data Consultancy" [ref=e228] [cursor=pointer]:
              - /url: https://arimac.digital/consultancy/#data-consultancy
          - listitem [ref=e229]:
            - link "Digital Consultancy" [ref=e230] [cursor=pointer]:
              - /url: https://arimac.digital/consultancy/#digital-consultancy
      - generic [ref=e231]:
        - paragraph [ref=e232]: Creative Studio
        - list [ref=e234]:
          - listitem [ref=e235]:
            - link "Design Studio" [ref=e236] [cursor=pointer]:
              - /url: https://arimac.digital/creative-studio/
          - listitem [ref=e237]:
            - link "Anthropology Unit" [ref=e238] [cursor=pointer]:
              - /url: https://arimac.digital/creative-studio/
      - generic [ref=e239]:
        - paragraph [ref=e240]: Arimac Subsidiaries
        - list [ref=e242]:
          - listitem [ref=e243]:
            - link "Arimac Fintech" [ref=e244] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e245]:
            - link "Arimac Telco" [ref=e246] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e247]:
            - link "Arimac Digital Services" [ref=e248] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e249]:
            - link "Arimac Airspace" [ref=e250] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e251]:
            - link "Arimac Games" [ref=e252] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e253]:
            - link "Arimac Deep Tech" [ref=e254] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e255]:
            - link "Arimac Venture Studio" [ref=e256] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
  - contentinfo [ref=e257]:
    - generic [ref=e258]:
      - generic [ref=e260]:
        - generic [ref=e261]:
          - paragraph [ref=e262]: Arimac Digital Services
          - paragraph [ref=e264]:
            - text: No. 202-203, Pinnacle Sheikh,
            - text: Zayed Road, Al Barsha First, Dubai, UAE.
        - generic [ref=e265]:
          - paragraph [ref=e266]: Arimac Lanka (Pvt) Ltd
          - paragraph [ref=e268]:
            - text: No. 02, 6th Lane,
            - text: Colombo 00300, Sri Lanka.
        - generic [ref=e269]:
          - paragraph [ref=e270]: Arimac Innovation Studio
          - paragraph [ref=e272]:
            - text: No. 216, 17 Athurugiriya Road,
            - text: Pannipitiya, Sri Lanka.
        - generic [ref=e275]:
          - link "Arimac on Facebook (opens in a new tab)" [ref=e276] [cursor=pointer]:
            - /url: https://www.facebook.com/TeamArimac/
            - generic [ref=e277]: 
          - link "Arimac on Instagram (opens in a new tab)" [ref=e278] [cursor=pointer]:
            - /url: https://www.instagram.com/arimac.digital/
            - generic [ref=e279]: 
          - link "Arimac on LinkedIn (opens in a new tab)" [ref=e280] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/arimac/
            - generic [ref=e281]: 
          - link "Arimac on X (opens in a new tab)" [ref=e282] [cursor=pointer]:
            - /url: https://x.com/teamarimac
            - generic [ref=e283]: 
          - link "Arimac on YouTube (opens in a new tab)" [ref=e284] [cursor=pointer]:
            - /url: https://www.youtube.com/user/ArimacStudios/
            - generic [ref=e285]: 
      - text:     
      - generic [ref=e286]:
        - paragraph [ref=e288]: Copyright © Arimac 2026. All Rights Reserved.
        - list [ref=e292]:
          - listitem [ref=e293]:
            - link "Terms of Use" [ref=e294] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/terms-of-use/
          - listitem [ref=e295]:
            - link "Privacy Policy" [ref=e296] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/privacy-policy/
          - listitem [ref=e297]:
            - link "Cookies Policy" [ref=e298] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/cookies-policy/
          - listitem [ref=e299]:
            - link "Vulnerability Disclosure Policy" [ref=e300] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/vulnerability-disclosure-policy/
  - generic:
    - generic:
      - generic:
        - generic:
          - generic:
            - text: AI Assistant
            - generic: Offline
          - button "Close chat":
            - img
        - generic:
          - generic: Ask me anything to get started.
    - generic [ref=e302]:
      - textbox "Ask anything..." [ref=e303]
      - button "Start voice assistant" [ref=e305] [cursor=pointer]:
        - generic:
          - img
```

# Test source

```ts
  1  | import {test, expect} from '@playwright/test';
  2  | 
  3  | test('Arimac Contact Us Form Submission', async ({ page }) => {
  4  |     await page.goto('https://arimac-web-2026.arimac.tech/contact-us/');
  5  |     await page.getByPlaceholder('Your Name *').fill('Pasan Piyumal');
  6  |     await page.getByPlaceholder('Business Email *').fill('pasanpiyumal@example.com');
  7  |     await page.getByPlaceholder('Phone Number *').fill('81234567');
> 8  |     await page.locator('select').selectOption('Telcom');
     |                                  ^ Error: locator.selectOption: Test timeout of 30000ms exceeded.
  9  |     await page.getByPlaceholder('Your Message *').fill('This is a test message for the contact form.');
  10 |     await page.locator('input[type="checkbox"]').check();
  11 |     await page.getByRole('button', { name: 'Submit form' }).click();
  12 |     // 'Thank you' කියලා පටන් ගන්න මැසේජ් එක පේජ් එකේ පේන්න තියෙනවද බලනවා
  13 |     // (exact: false දැම්මම අකුරු කැපිටල්/සිම්පල් වුණත්, ලාවට වචන ගැලපුණත් ලස්සනට අල්ලගන්නවා)
  14 | }); 
```