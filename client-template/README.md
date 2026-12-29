# Kernel ZA — Client Website Starter

A reusable, static HTML/CSS/JavaScript foundation for small-business websites. Copy this folder into a new client repository and customise it for that client's actual brand, audience, services and content.

## Included
- Responsive single-page structure with Home, About, Services, Work/Gallery and Contact sections.
- Accessible navigation, skip link, keyboard focus states and reduced-motion support.
- Netlify Forms enquiry form with honeypot and thank-you page.
- Editable design tokens in `styles.css`.
- Small, disclosed “Website by Kernel ZA” footer credit.
- No framework, build step or paid dependency.

## Before every client launch
1. Replace every `[PLACEHOLDER]` and remove sections the client does not need.
2. Use the client's real logo, colours, typography, photography and brand voice. Do not retain the starter palette by default if it conflicts with their identity.
3. Confirm business name, services, prices, contact details, location/service area and opening hours with the client.
4. Replace the sample image blocks with properly licensed client images; add useful alt text.
5. Update page title, meta description, canonical URL, social preview metadata and favicon.
6. Give the enquiry form a unique name per client. Deploy to Netlify and submit a real test enquiry before launch.
7. Create and verify client-specific privacy and terms pages. Do not publish generic legal placeholders as final policies.
8. Test every link, form, phone/email link, layout breakpoint and keyboard interaction.
9. Check contrast, image sizes, loading performance and mobile usability.
10. Confirm the client owns and controls their domain. The client purchases and pays for it; Kernel ZA only configures it with authorised access.
11. Keep the “Website by Kernel ZA” footer credit disclosed in the quote/scope and link it to https://za-web-spark.lovable.app only if that is still Kernel ZA's approved live domain. Otherwise update it to Kernel ZA's current domain before launch.

## Netlify
This is a static site. Set the publish directory to this folder (or copy its contents to the repository root). Netlify detects the HTML form after deployment. The form redirects to `/thank-you/`.

## Customisation
- Edit the CSS variables at the top of `styles.css`.
- Replace the brand name, navigation and section copy in `index.html`.
- Duplicate or remove service cards as needed.
- Use the work/gallery section for genuine projects, products, spaces or portfolio images. Remove it if it adds no value.
- Keep motion subtle and purposeful; the site must remain usable with reduced motion enabled.

This is a starter, not a finished client website. Client facts, assets, consent wording and legal documents must be verified before publication.
