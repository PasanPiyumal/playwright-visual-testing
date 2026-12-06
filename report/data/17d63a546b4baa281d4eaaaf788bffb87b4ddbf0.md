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
Error: locator.waitFor: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('combobox', { name: 'Selected country' }) to be visible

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
              - generic [ref=e52]: 96%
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
            - textbox "Business Email *" [active] [ref=e74]: pasan.piyumal@example.com
          - paragraph [ref=e77]:
            - textbox "Phone Number *" [ref=e79]
          - paragraph [ref=e82]:
            - combobox [ref=e84]:
              - option "Select area of interest *" [selected]
              - option "Fintech"
              - option "Telcom"
              - option "Aviation"
              - option "AI-Powered Automation"
              - option "Immersive Experiences"
              - option "Interactive Media"
              - option "Loyalty & Engagement"
          - paragraph [ref=e87]:
            - textbox "Your Message *" [ref=e89]
          - paragraph [ref=e91]:
            - generic [ref=e95]:
              - checkbox "I have read and understand the terms and conditions and privacy policy." [ref=e96] [cursor=pointer]
              - generic [ref=e97]:
                - text: I have read and understand the
                - link "terms and conditions" [ref=e98] [cursor=pointer]:
                  - /url: /terms-of-use/
                - text: and
                - link "privacy policy." [ref=e99] [cursor=pointer]:
                  - /url: /privacy-policy/
          - paragraph [ref=e100]:
            - button "Submit form" [ref=e101] [cursor=pointer]
    - generic [ref=e104]:
      - generic [ref=e106]:
        - heading "Let's build what's next, together." [level=2] [ref=e107]
        - generic [ref=e108]:
          - paragraph [ref=e109]: We're here to support your journey every step of the way whether it's across continents or right around the corner.
          - paragraph [ref=e110]: Come say hello or find us at one of our global locations.
      - generic [ref=e111]:
        - generic [ref=e112]:
          - generic [ref=e113]:
            - img "Arimac Tech Hub flag" [ref=e115]
            - heading "Arimac Tech Hub" [level=3] [ref=e116]
          - generic [ref=e117]:
            - paragraph [ref=e118]: 6th Lane,
            - paragraph [ref=e119]: Colombo 00300,
            - paragraph [ref=e120]: Sri Lanka
          - link "Get Directions" [ref=e121] [cursor=pointer]:
            - /url: https://maps.app.goo.gl/4GvTeSV59c49HWEMA
            - generic [ref=e122]: Get Directions
            - img [ref=e123]
        - generic [ref=e126]:
          - generic [ref=e127]:
            - img "Arimac Digital Services flag" [ref=e129]
            - heading "Arimac Digital Services" [level=3] [ref=e130]
          - generic [ref=e131]:
            - paragraph [ref=e132]: Sheikh Zayed Road,
            - paragraph [ref=e133]: Al Barsha First,
            - paragraph [ref=e134]: Dubai, UAE
          - link "Get Directions" [ref=e135] [cursor=pointer]:
            - /url: https://maps.google.com/?q=Sheikh+Zayed+Road,+Al+Barsha+First,+Dubai,+UAE
            - generic [ref=e136]: Get Directions
            - img [ref=e137]
    - generic [ref=e142]:
      - generic [ref=e143]:
        - heading "Let's keep the conversation going." [level=1] [ref=e144]
        - heading "Insights. Innovation. Impact. Follow us across your favorite platforms and stay plugged in to what's next." [level=3] [ref=e145]
      - generic [ref=e146]:
        - link "facebook" [ref=e147] [cursor=pointer]:
          - /url: https://www.facebook.com/TeamArimac/
          - img "facebook" [ref=e148]
        - link "instagram" [ref=e149] [cursor=pointer]:
          - /url: https://www.instagram.com/arimac.digital/
          - img "instagram" [ref=e150]
        - link "linkedin" [ref=e151] [cursor=pointer]:
          - /url: https://www.linkedin.com/company/arimac-lanka/
          - img "linkedin" [ref=e152]
        - link "twitter" [ref=e153] [cursor=pointer]:
          - /url: https://twitter.com/teamarimac
          - img "twitter" [ref=e154]
        - link "youtube" [ref=e155] [cursor=pointer]:
          - /url: https://www.youtube.com/user/ArimacStudios
          - img "youtube" [ref=e156]
  - contentinfo [ref=e157]:
    - generic [ref=e160]:
      - generic [ref=e161]:
        - paragraph [ref=e162]: Solutions
        - list [ref=e164]:
          - listitem [ref=e165]:
            - link "AI & Automation Service" [ref=e166] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/ai-automation-service/
          - listitem [ref=e167]:
            - link "Deep Tech" [ref=e168] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/deep-tech/
          - listitem [ref=e169]:
            - link "Cloud Infrastructure" [ref=e170] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/cloud-infrastructure/
          - listitem [ref=e171]:
            - link "Data Analytics & Insights" [ref=e172] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/data-analytics-insights/
          - listitem [ref=e173]:
            - link "Digital Marketing and Brand Experience" [ref=e174] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/digital-marketing-and-brand-experience/
          - listitem [ref=e175]:
            - link "Design Anthropology" [ref=e176] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/design-anthropology/
          - listitem [ref=e177]:
            - link "Mobile Application Development" [ref=e178] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/mobile-application-development/
          - listitem [ref=e179]:
            - link "Immersive Computing" [ref=e180] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/immersive-computing/
          - listitem [ref=e181]:
            - link "Product Innovation & Experience Design" [ref=e182] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/product-innovation-experience-design/
          - listitem [ref=e183]:
            - link "Strategy & Consulting" [ref=e184] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/strategy-consulting/
          - listitem [ref=e185]:
            - link "Software Engineering & Development" [ref=e186] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/software-engineering-development/
          - listitem [ref=e187]:
            - link "Robotics" [ref=e188] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/robotics/
      - generic [ref=e189]:
        - paragraph [ref=e190]: Consultancy
        - list [ref=e192]:
          - listitem [ref=e193]:
            - link "Design Consultancy" [ref=e194] [cursor=pointer]:
              - /url: https://arimac.digital/consultancy#design-consultancy
          - listitem [ref=e195]:
            - link "Data Consultancy" [ref=e196] [cursor=pointer]:
              - /url: https://arimac.digital/consultancy#data-consultancy
          - listitem [ref=e197]:
            - link "Digital Consultancy" [ref=e198] [cursor=pointer]:
              - /url: https://arimac.digital/consultancy#digital-consultancy
      - generic [ref=e199]:
        - paragraph [ref=e200]: Creative Studio
        - list [ref=e202]:
          - listitem [ref=e203]:
            - link "Design Studio" [ref=e204] [cursor=pointer]:
              - /url: https://arimac.digital/creative-studio
          - listitem [ref=e205]:
            - link "Anthropology Unit" [ref=e206] [cursor=pointer]:
              - /url: https://arimac.digital/creative-studio
      - generic [ref=e207]:
        - paragraph [ref=e208]: Arimac Subsidiaries
        - list [ref=e210]:
          - listitem [ref=e211]:
            - link "Arimac Fintech" [ref=e212] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e213]:
            - link "Arimac Telco" [ref=e214] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e215]:
            - link "Arimac Digital Services" [ref=e216] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e217]:
            - link "Arimac Airspace" [ref=e218] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e219]:
            - link "Arimac Games" [ref=e220] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e221]:
            - link "Arimac Deep Tech" [ref=e222] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
          - listitem [ref=e223]:
            - link "Arimac Venture Studio" [ref=e224] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/coming-soon/
  - contentinfo [ref=e225]:
    - generic [ref=e226]:
      - generic [ref=e228]:
        - generic [ref=e229]:
          - paragraph [ref=e230]: Arimac Digital Services
          - paragraph [ref=e232]:
            - text: No. 202-203, Pinnacle Sheikh
            - text: Zayed Road, Al Barsha First, Dubai, UAE.
        - generic [ref=e233]:
          - paragraph [ref=e234]: Arimac Tech Hub
          - paragraph [ref=e236]:
            - text: No. 02, 6th Lane,
            - text: Colombo 00300, Sri Lanka.
        - generic [ref=e237]:
          - paragraph [ref=e238]: Arimac Innovation Studio
          - paragraph [ref=e240]:
            - text: No. 216, 17 Athurugiriya Road
            - text: Pannipitiya, Sri Lanka.
        - generic [ref=e243]:
          - link "Social_media" [ref=e244] [cursor=pointer]:
            - /url: https://www.facebook.com/TeamArimac/
          - link "Social_media" [ref=e246] [cursor=pointer]:
            - /url: https://www.instagram.com/arimac.digital/
          - link "Social_media" [ref=e248] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/arimac/
          - link "Social_media" [ref=e250] [cursor=pointer]:
            - /url: https://x.com/teamarimac
          - link "Social_media" [ref=e252] [cursor=pointer]:
            - /url: https://www.youtube.com/user/ArimacStudios/
      - generic [ref=e254]:
        - paragraph [ref=e256]:
          - text: Copyright © Arimac
          - text: . All Rights Reserved.
        - list [ref=e260]:
          - listitem [ref=e261]:
            - link "Terms of Use" [ref=e262] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/terms-of-use/
          - listitem [ref=e263]:
            - link "Privacy Policy" [ref=e264] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/privacy-policy/
          - listitem [ref=e265]:
            - link "Cookies Policy" [ref=e266] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/cookies-policy/
          - listitem [ref=e267]:
            - link "Vulnerability Disclosure Policy" [ref=e268] [cursor=pointer]:
              - /url: https://arimac-web-2026.arimac.tech/vulnerability-disclosure-policy/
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
> 31 |             await this.countryDropdown.waitFor({ state: 'visible' });
     |                                        ^ Error: locator.waitFor: Test timeout of 30000ms exceeded.
  32 |             await this.countryDropdown.click();
  33 |             await this.countrySearch.fill('Sri');
  34 |             await this.sriLankaOption.waitFor({ state: 'visible' });
  35 |             await this.sriLankaOption.click();
  36 |             await this.phoneInput.fill(phone);
  37 |             await this.serviceSelect.selectOption(service);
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