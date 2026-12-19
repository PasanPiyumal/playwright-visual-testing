# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: arimacContactUsPOM.spec.js >> Arimac Contact Us Form Submission for Pasan Piyumal
- Location: tests/arimacContactUsPOM.spec.js:7:5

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
    45 × waiting for element to be visible and enabled
       - did not find some options
     - retrying select option action
       - waiting 500ms

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - banner [ref=e2]:
    - generic [ref=e4]:
      - link "arimac Logo" [ref=e5] [cursor=pointer]:
        - /url: /
        - img "arimac Logo" [ref=e6]
      - list [ref=e8]:
        - listitem [ref=e9]:
          - link "Services" [ref=e10] [cursor=pointer]:
            - /url: "#"
            - text: Services
            - generic [ref=e11]: 
        - listitem [ref=e12]:
          - link "Solutions" [ref=e13] [cursor=pointer]:
            - /url: "#"
            - text: Solutions
            - generic [ref=e14]: 
        - listitem [ref=e15]:
          - link "Consultancy" [ref=e16] [cursor=pointer]:
            - /url: https://arimac-web-2026.arimac.tech/consultancy/
        - listitem [ref=e17]:
          - link "Creative Studio" [ref=e18] [cursor=pointer]:
            - /url: https://arimac-web-2026.arimac.tech/creative-studio/
        - listitem [ref=e19]:
          - link "Case Studies" [ref=e20] [cursor=pointer]:
            - /url: "#"
            - text: Case Studies
            - generic [ref=e21]: 
        - listitem [ref=e22]:
          - link "Company" [ref=e23] [cursor=pointer]:
            - /url: "#"
            - text: Company
            - generic [ref=e24]: 
      - generic [ref=e25]:
        - generic [ref=e26]:
          - button "Contact Sales"
        - button "Toggle theme" [ref=e28] [cursor=pointer]
  - main [ref=e31]:
    - generic [ref=e34]:
      - generic [ref=e35]:
        - generic [ref=e36]:
          - paragraph [ref=e37]: Global tech. Real impact.
          - paragraph [ref=e38]: Let's build what's next.
          - paragraph [ref=e39]: Arimac is not your typical tech partner. We are the force behind some of the world's most intelligent, immersive, and future-ready solutions. Whether you are scaling for growth, chasing innovation, or solving mission-critical challenges, we are here to engineer bold outcomes across industries.
        - generic [ref=e40]:
          - generic [ref=e41]:
            - heading "Global impact," [level=3] [ref=e42]
            - heading "measurable results." [level=3] [ref=e43]
          - generic [ref=e44]:
            - generic [ref=e45]:
              - generic [ref=e46]: 850+
              - generic [ref=e47]:
                - text: Digital solutions
                - text: delivered
            - generic [ref=e48]:
              - generic [ref=e49]: 15+
              - generic [ref=e50]: Years in the industry
            - generic [ref=e51]:
              - generic [ref=e52]: 90%
              - generic [ref=e53]:
                - text: Client retention &
                - text: referral rate
            - generic [ref=e54]:
              - generic [ref=e55]: 330Mn+
              - generic [ref=e56]: Digital lives touched
      - generic [ref=e59]:
        - generic [ref=e60]:
          - status
          - list
        - form "Contact form" [ref=e61]:
          - paragraph [ref=e67]:
            - textbox "Your Name *" [ref=e69]: Pasan Piyumal
          - paragraph [ref=e72]:
            - textbox "Business Email *" [ref=e74]: pasan.piyumal@example.com
          - paragraph [ref=e77]:
            - generic [ref=e79]:
              - combobox "Selected country" [ref=e81]:
                - generic [ref=e84]: Sri Lanka +94
                - generic [ref=e86]: "+94"
              - textbox "Phone Number *" [active] [ref=e87]: 123 456 789
          - paragraph [ref=e90]:
            - combobox [ref=e92]:
              - option "Select area of interest *" [selected]
              - option "Fintech"
              - option "Telecom"
              - option "Aviation"
              - option "AI-Powered Automation"
              - option "Immersive Experiences"
              - option "Interactive Media"
              - option "Loyalty & Engagement"
          - paragraph [ref=e95]:
            - textbox "Your Message *" [ref=e97]
          - paragraph [ref=e99]:
            - generic [ref=e103]:
              - checkbox "I have read and understand the terms and conditions and privacy policy." [ref=e104] [cursor=pointer]
              - generic [ref=e105]:
                - text: I have read and understand the
                - link "terms and conditions" [ref=e106] [cursor=pointer]:
                  - /url: /terms-of-use/
                - text: and
                - link "privacy policy." [ref=e107] [cursor=pointer]:
                  - /url: /privacy-policy/
          - paragraph [ref=e108]:
            - button "Submit form" [ref=e109] [cursor=pointer]
    - generic [ref=e112]:
      - generic [ref=e114]:
        - heading "Let's build what's next, together." [level=2] [ref=e115]
        - generic [ref=e116]:
          - paragraph [ref=e117]: We're here to support your journey every step of the way, whether it's across continents or right around the corner.
          - paragraph [ref=e118]: Come say hello or find us at one of our global locations.
      - generic [ref=e119]:
        - generic [ref=e120]:
          - generic [ref=e121]:
            - img "Arimac Tech Hub flag" [ref=e123]
            - heading "Arimac Lanka (Pvt) Ltd" [level=3] [ref=e124]
          - generic [ref=e125]:
            - paragraph [ref=e126]: 6th Lane,
            - paragraph [ref=e127]: Colombo 00300,
            - paragraph [ref=e128]: Sri Lanka
          - link "Get Directions" [ref=e129] [cursor=pointer]:
            - /url: https://maps.app.goo.gl/4GvTeSV59c49HWEMA
            - generic [ref=e130]: Get Directions
            - img [ref=e131]
        - generic [ref=e133]:
          - generic [ref=e134]:
            - img "Arimac Digital Services flag" [ref=e136]
            - heading "Arimac Digital Services" [level=3] [ref=e137]
          - generic [ref=e138]:
            - paragraph [ref=e139]: No. 202-203, Pinnacle Sheikh,
            - paragraph [ref=e140]: Zayed Road, Al Barsha First,
            - paragraph [ref=e141]: Dubai, UAE.
          - link "Get Directions" [ref=e142] [cursor=pointer]:
            - /url: https://www.google.com/maps?q=Sheikh+Zayed+Road,+Al+Barsha+First,+Dubai,+UAE
            - generic [ref=e143]: Get Directions
            - img [ref=e144]
    - generic [ref=e148]:
      - generic [ref=e149]:
        - heading "Let's keep the conversation going." [level=1] [ref=e150]
        - heading "Insights. Innovation. Impact. Follow us across your favorite platforms and stay plugged in to what's next." [level=3] [ref=e151]
      - generic [ref=e152]:
        - link "Arimac on Facebook (opens in a new tab)" [ref=e153]:
          - /url: https://www.facebook.com/TeamArimac/
        - link "Arimac on Instagram (opens in a new tab)" [ref=e154]:
          - /url: https://www.instagram.com/arimac.digital/
        - link "Arimac on LinkedIn (opens in a new tab)" [ref=e155]:
          - /url: https://www.linkedin.com/company/arimac/
        - link "Arimac on X (opens in a new tab)" [ref=e156]:
          - /url: https://x.com/teamarimac
        - link "Arimac on YouTube (opens in a new tab)" [ref=e157]:
          - /url: https://www.youtube.com/user/ArimacStudios
  - contentinfo [ref=e158]:
    - generic [ref=e161]:
      - generic [ref=e162]:
        - paragraph [ref=e163]: Solutions
        - list [ref=e165]:
          - listitem [ref=e166]:
            - link "Fintech" [ref=e167]:
              - /url: https://thefinspace.io/
          - listitem [ref=e168]:
            - link "AI-Powered Automation" [ref=e169]:
              - /url: https://agentos.ventures/
          - listitem [ref=e170]:
            - link "Interactive Media" [ref=e171]:
              - /url: https://imi.games/
          - listitem [ref=e172]:
            - link "Telecom" [ref=e173]:
              - /url: https://arimac-web-2026.arimac.tech/platform-play-arimac-telcospace/
          - listitem [ref=e174]:
            - link "Aviation" [ref=e175]:
              - /url: https://arimac-web-2026.arimac.tech/platform-play-arimac-air-space/
          - listitem [ref=e176]:
            - link "Metamerse" [ref=e177]:
              - /url: https://arimac-web-2026.arimac.tech/case-study/platform-play-arimac-metamerse/
          - listitem [ref=e178]:
            - link "Loyalty" [ref=e179]:
              - /url: https://cxforge.com/
      - generic [ref=e180]:
        - paragraph [ref=e181]: Services
        - list [ref=e183]:
          - listitem [ref=e184]:
            - link "AI & Automation Service" [ref=e185]:
              - /url: https://arimac-web-2026.arimac.tech/ai-automation-service/
          - listitem [ref=e186]:
            - link "Deep Tech" [ref=e187]:
              - /url: https://arimac-web-2026.arimac.tech/deep-tech/
          - listitem [ref=e188]:
            - link "Cloud Infrastructure" [ref=e189]:
              - /url: https://arimac-web-2026.arimac.tech/cloud-infrastructure/
          - listitem [ref=e190]:
            - link "Data Analytics & Insights" [ref=e191]:
              - /url: https://arimac-web-2026.arimac.tech/data-analytics-insights/
          - listitem [ref=e192]:
            - link "Digital Marketing and Brand Experience" [ref=e193]:
              - /url: https://arimac-web-2026.arimac.tech/digital-marketing-and-brand-experience/
          - listitem [ref=e194]:
            - link "Design Anthropology" [ref=e195]:
              - /url: https://arimac-web-2026.arimac.tech/design-anthropology/
          - listitem [ref=e196]:
            - link "Mobile Application Development" [ref=e197]:
              - /url: https://arimac-web-2026.arimac.tech/mobile-application-development/
          - listitem [ref=e198]:
            - link "Immersive Computing" [ref=e199]:
              - /url: https://arimac-web-2026.arimac.tech/immersive-computing/
          - listitem [ref=e200]:
            - link "Product Innovation & Experience Design" [ref=e201]:
              - /url: https://arimac-web-2026.arimac.tech/product-innovation-experience-design/
          - listitem [ref=e202]:
            - link "Strategy & Consulting" [ref=e203]:
              - /url: https://arimac-web-2026.arimac.tech/strategy-consulting/
          - listitem [ref=e204]:
            - link "Software Engineering & Development" [ref=e205]:
              - /url: https://arimac-web-2026.arimac.tech/software-engineering-development/
          - listitem [ref=e206]:
            - link "Robotics" [ref=e207]:
              - /url: https://arimac-web-2026.arimac.tech/robotics/
      - generic [ref=e208]:
        - paragraph [ref=e209]: Consultancy
        - list [ref=e211]:
          - listitem [ref=e212]:
            - link "Design Consultancy" [ref=e213]:
              - /url: https://arimac.digital/consultancy/#design-consultancy
          - listitem [ref=e214]:
            - link "Data Consultancy" [ref=e215]:
              - /url: https://arimac.digital/consultancy/#data-consultancy
          - listitem [ref=e216]:
            - link "Digital Consultancy" [ref=e217]:
              - /url: https://arimac.digital/consultancy/#digital-consultancy
      - generic [ref=e218]:
        - paragraph [ref=e219]: Creative Studio
        - list [ref=e221]:
          - listitem [ref=e222]:
            - link "Design Studio" [ref=e223]:
              - /url: https://arimac.digital/creative-studio/
          - listitem [ref=e224]:
            - link "Anthropology Unit" [ref=e225]:
              - /url: https://arimac.digital/creative-studio/
      - generic [ref=e226]:
        - paragraph [ref=e227]: Arimac Subsidiaries
        - list [ref=e229]:
          - listitem [ref=e230]:
            - link "Arimac Fintech" [ref=e231]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e232]:
            - link "Arimac Telco" [ref=e233]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e234]:
            - link "Arimac Digital Services" [ref=e235]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e236]:
            - link "Arimac Airspace" [ref=e237]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e238]:
            - link "Arimac Games" [ref=e239]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e240]:
            - link "Arimac Deep Tech" [ref=e241]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e242]:
            - link "Arimac Venture Studio" [ref=e243]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
  - contentinfo [ref=e244]:
    - generic [ref=e245]:
      - generic [ref=e247]:
        - generic [ref=e248]:
          - paragraph [ref=e249]: Arimac Digital Services
          - paragraph [ref=e251]:
            - text: No. 202-203, Pinnacle Sheikh,
            - text: Zayed Road, Al Barsha First, Dubai, UAE.
        - generic [ref=e252]:
          - paragraph [ref=e253]: Arimac Lanka (Pvt) Ltd
          - paragraph [ref=e255]:
            - text: No. 02, 6th Lane,
            - text: Colombo 00300, Sri Lanka.
        - generic [ref=e256]:
          - paragraph [ref=e257]: Arimac Innovation Studio
          - paragraph [ref=e259]:
            - text: No. 216, 17 Athurugiriya Road,
            - text: Pannipitiya, Sri Lanka.
        - generic [ref=e262]:
          - link "Arimac on Facebook (opens in a new tab)" [ref=e263]:
            - /url: https://www.facebook.com/TeamArimac/
            - generic [ref=e264]: 
          - link "Arimac on Instagram (opens in a new tab)" [ref=e265]:
            - /url: https://www.instagram.com/arimac.digital/
            - generic [ref=e266]: 
          - link "Arimac on LinkedIn (opens in a new tab)" [ref=e267]:
            - /url: https://www.linkedin.com/company/arimac/
            - generic [ref=e268]: 
          - link "Arimac on X (opens in a new tab)" [ref=e269]:
            - /url: https://x.com/teamarimac
            - generic [ref=e270]: 
          - link "Arimac on YouTube (opens in a new tab)" [ref=e271]:
            - /url: https://www.youtube.com/user/ArimacStudios/
            - generic [ref=e272]: 
      - text:     
      - generic [ref=e273]:
        - paragraph [ref=e275]: Copyright © Arimac 2026. All Rights Reserved.
        - list [ref=e279]:
          - listitem [ref=e280]:
            - link "Terms of Use" [ref=e281]:
              - /url: https://arimac-web-2026.arimac.tech/terms-of-use/
          - listitem [ref=e282]:
            - link "Privacy Policy" [ref=e283]:
              - /url: https://arimac-web-2026.arimac.tech/privacy-policy/
          - listitem [ref=e284]:
            - link "Cookies Policy" [ref=e285]:
              - /url: https://arimac-web-2026.arimac.tech/cookies-policy/
          - listitem [ref=e286]:
            - link "Vulnerability Disclosure Policy" [ref=e287]:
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
    - generic [ref=e289]:
      - textbox "Ask anything..." [ref=e290]
      - button "Start voice assistant" [ref=e292] [cursor=pointer]:
        - generic:
          - img
```

# Test source

```ts
  1  | class ContactUsPage {
  2  |     constructor(page) {
  3  |         this.page = page;
  4  |         this.cookieAcceptButton = page.getByRole('button', { name: 'Accept All' });
  5  |         this.nameInput = page.getByPlaceholder('Your Name *');
  6  |         this.emailInput = page.getByPlaceholder('Business Email *');
  7  |         this.countryDropdown = page.getByRole('combobox', { name: 'Selected country' });    
  8  |         this.countrySearch = page.getByRole('combobox', { name: 'Search' });
  9  |         this.sriLankaOption = page.getByLabel('Contact form').getByText('Sri Lanka');
  10 |         this.phoneInput = page.getByPlaceholder('Phone Number *');
  11 |         this.serviceSelect = page.locator('select');
  12 |         this.messageInput = page.getByPlaceholder('Your Message *');
  13 |         this.termsCheckbox = page.locator('input[type="checkbox"]');
  14 |         this.submitButton = page.getByRole('button', { name: 'Submit form' });
  15 | 
  16 |     }
  17 | 
  18 |         async navigate() {
  19 |             // 💡 Config එකෙන් එන global baseURL එකට කෙළින්ම යන්න කියනවා
  20 |             await this.page.goto('/contact-us/');
  21 |         }
  22 | 
  23 |         async acceptCookies() {
  24 |             await this.cookieAcceptButton.click();
  25 |             await this.cookieAcceptButton.waitFor({ state: 'detached' }); // Wait for the popup to disappear
  26 |         }
  27 | 
  28 |         async submitForm(name, email, phone, service, message) {
  29 |             await this.nameInput.fill(name);
  30 |             await this.emailInput.fill(email);
  31 |             await this.countryDropdown.waitFor({ state: 'visible' });
  32 |             await this.countryDropdown.click();
  33 |             await this.countrySearch.fill('Sri');
  34 |             await this.sriLankaOption.waitFor({ state: 'visible' });
  35 |             await this.sriLankaOption.click();
  36 |             await this.phoneInput.fill(phone);
> 37 |             await this.serviceSelect.selectOption(service);
     |                                      ^ Error: locator.selectOption: Test timeout of 30000ms exceeded.
  38 |             await this.messageInput.fill(message);
  39 |             await this.termsCheckbox.check();
  40 |             await this.submitButton.click();
  41 | 
  42 |         }
  43 | }
  44 | module.exports = { ContactUsPage };
  45 | 
  46 | 
  47 | 
```