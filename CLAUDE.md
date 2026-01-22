# CLAUDE.md - AI Assistant Guide for Imai Tatami Shop Homepage Project

## Project Overview

### Purpose
This repository contains the homepage for **今井畳店 (Imai Tatami Shop)**, a second-generation tatami mat shop and handyman service based in Okazaki, Japan. The business specializes in traditional tatami mat services (re-covering, new installation) and various household assistance tasks (gardening, painting, furniture repair, etc.).

### Project Status
**Status**: New Project - Initial Development Phase
- Repository initialized but no code yet
- Planning phase with defined structure and content requirements
- Ready for initial implementation

### Target Audience
- Local residents in Okazaki City and surrounding areas (Nagoya to Toyokawa)
- Homeowners needing tatami services or household repairs
- Customers seeking a trustworthy, local service provider

## Project Goals & Requirements

### Core Message
**Main Catchphrase**: "畳の張り替えから、電球交換まで。岡崎の暮らしに寄り添って2代目、今井畳店です。"
(From tatami mat replacement to light bulb changes. Second generation Imai Tatami Shop, supporting life in Okazaki.)

**Sub-Catchphrase**: "いい加減な仕事はしたくない。だから、お見積りだけでも喜んで飛んでいきます！"
(We don't do sloppy work. That's why we're happy to come out just for an estimate!)

### Key Brand Values
1. **誠実な仕事 (Honest Work)**: Second-generation owner committed to quality tatami craftsmanship
2. **地域密着 (Local Connection)**: Quick response and strong community ties in Okazaki
3. **親しみやすさ (Approachability)**: "DIY-level tasks? Leave it to us!" - lowering barriers for customer requests
4. **フットワークの軽さ (Quick Response)**: "Estimates alone are welcome!" - emphasizing accessibility

## Website Structure

### Recommended Format
**Landing Page (Single Page Design)** - All content on one scrollable page for simplicity and better mobile experience.

### Page Sections (in order)

#### 1. Main Visual / Hero Section
- **Content**: Photo of the owner (father) with a smile OR working scene + main catchphrase
- **Elements**:
  - Large hero image
  - Catchphrase overlay
  - Clear call-to-action button (e.g., "お見積り依頼" / "Request Estimate")

#### 2. Why Choose Us / 選ばれる理由
- **Focus**: Two main pillars
  1. "2代目の誠実な畳仕事" (Second-generation honest tatami work)
  2. "地域密着のフットワーク" (Local quick-response service)
- **Presentation**: Visual cards or icons with brief descriptions

#### 3. Tatami Services / 畳サービス
- **Services Listed**:
  - 表替え (Re-covering)
  - 新調 (New tatami installation)
- **Pricing**: Use placeholder text like "お気軽にお問い合わせください" (Please inquire) - prices to be determined later
- **Visual**: Photos of tatami work, before/after if available

#### 4. Handyman Services / 便利屋メニュー
- **Services Listed**:
  - 草むしり (Weeding)
  - ペンキ塗り (Painting)
  - 家具修理 (Furniture repair)
  - その他、暮らしの助っ人 (Other household assistance)
- **Tone**: "日曜大工レベルならお任せ！" (DIY-level tasks? Leave it to us!)
- **Visual**: Icons or simple illustrations

#### 5. Owner Introduction / 店主紹介
- **Content**:
  - Photo of the owner (father)
  - Personal message emphasizing "感謝されるのが一番嬉しい" (Being appreciated is the greatest joy)
  - Brief background about being second generation
- **Tone**: Warm, personal, trustworthy

#### 6. Service Area / 対応エリア
- **Coverage**: Okazaki City center, extending to Nagoya ~ Toyokawa
- **Presentation**:
  - Map showing service area
  - List of covered cities/areas
  - Note about possible travel outside area upon request

#### 7. Contact Form / お問い合わせ
- **CRITICAL FEATURE**: Form must support **photo attachments**
- **Form Fields**:
  - Name (お名前)
  - Phone or Email (電話番号 or メールアドレス)
  - Service Type (サービス種類) - dropdown with tatami/handyman options
  - Message (お問い合わせ内容)
  - **Photo Upload** (写真添付) - for customers to send images of work needed
- **Additional Elements**:
  - Phone number prominently displayed
  - Business hours
  - Response time expectation

## Development Guidelines

### Technology Recommendations

Since this is a new project, consider these modern, maintainable options:

#### Option 1: Static Site Generator (Recommended for simplicity)
- **Astro** or **Next.js** with static export
- Benefits: Fast, SEO-friendly, easy to maintain
- Good for: Landing pages with minimal interactivity

#### Option 2: Modern HTML/CSS/JavaScript
- Pure HTML5, CSS3, JavaScript
- Benefits: No build process, direct deployment
- Good for: Very simple sites, minimal dependencies

#### Option 3: WordPress or CMS
- Benefits: Client can update content easily
- Considerations: Requires hosting with PHP/database

### Key Technical Requirements

1. **Responsive Design**
   - Mobile-first approach (many users will visit from smartphones)
   - Ensure photo upload works on mobile devices
   - Touch-friendly buttons and forms

2. **Performance**
   - Optimize images (use WebP with fallbacks)
   - Lazy loading for images
   - Minimize JavaScript for fast load times

3. **SEO Optimization**
   - Proper meta tags (title, description, OG tags)
   - Structured data for local business
   - Keywords: 畳, 表替え, 岡崎, 便利屋, etc.

4. **Accessibility**
   - Semantic HTML
   - Alt text for images
   - Proper heading hierarchy
   - Form labels and ARIA attributes

5. **Contact Form with Photo Upload**
   - Backend options:
     - FormSpree, Netlify Forms, or similar service
     - Custom backend (Node.js, PHP, etc.)
     - Email service integration
   - File size limits (e.g., 5MB per image)
   - Supported formats: JPG, PNG, HEIC
   - Multiple file upload support

### File Organization Conventions

```
/
├── index.html              # Main landing page
├── assets/
│   ├── css/
│   │   ├── main.css       # Main styles
│   │   └── responsive.css # Media queries
│   ├── js/
│   │   ├── main.js        # Main scripts
│   │   └── form.js        # Form handling
│   ├── images/
│   │   ├── hero/          # Hero/main images
│   │   ├── services/      # Service photos
│   │   ├── owner/         # Owner photos
│   │   └── icons/         # Icons and graphics
│   └── fonts/             # Custom fonts if needed
├── favicon.ico
├── robots.txt
├── sitemap.xml
└── CLAUDE.md              # This file
```

### Coding Conventions

#### HTML
- Use semantic HTML5 elements (`<header>`, `<nav>`, `<section>`, `<article>`, etc.)
- Include `lang="ja"` in `<html>` tag
- Use meaningful IDs for section navigation
- Include proper meta tags for SEO and social sharing

#### CSS
- Use CSS Grid and Flexbox for layouts
- Mobile-first media queries
- CSS custom properties (variables) for colors and spacing
- BEM naming convention for classes (optional but recommended)
- Ensure good contrast ratios for accessibility

#### JavaScript
- Vanilla JS preferred for simplicity (or minimal library usage)
- Form validation before submission
- Progressive enhancement (works without JS)
- Handle photo upload with proper error messages
- Smooth scrolling for navigation

### Japanese Language Considerations

1. **Typography**
   - Use web-safe Japanese fonts or Google Fonts (Noto Sans JP, M PLUS Rounded 1c)
   - Proper line-height for readability (1.7-2.0)
   - Consider vertical text for decorative elements

2. **Character Encoding**
   - Always use UTF-8: `<meta charset="UTF-8">`

3. **Text Content**
   - Use polite Japanese (丁寧語) throughout
   - Balance kanji and hiragana for readability
   - Consider furigana for business name in headers

### Design Principles

1. **Warm and Approachable**
   - Use warm colors (wood tones, greens, soft yellows)
   - Friendly, readable fonts
   - Personal photos over stock images

2. **Trustworthy**
   - Clean, professional layout
   - Consistent spacing and alignment
   - High-quality photos

3. **Local Focus**
   - Emphasize Okazaki connection
   - Use local landmarks or references if appropriate
   - Show map with clear service area

## Content Placeholders

### Items Needing Client Input

- [ ] High-quality photo of owner (smiling, professional)
- [ ] Photos of tatami work (before/after if possible)
- [ ] Photos of handyman services
- [ ] Exact pricing for tatami services (or confirm "inquiry only")
- [ ] Business hours
- [ ] Detailed service area list
- [ ] Phone number and email address
- [ ] Business registration info (if needed for footer)

### Placeholder Text Patterns

When implementing before final content is available:
- Prices: "お気軽にお問い合わせください" (Please inquire)
- Photos: Use appropriate aspect ratio boxes with text labels
- Hours: "営業時間：平日 9:00-18:00（土日祝応相談）" (Business hours: Weekdays 9am-6pm, weekends negotiable)

## Development Workflow

### Initial Setup
1. Choose technology stack (see recommendations above)
2. Set up project structure
3. Create base HTML structure with all sections
4. Implement responsive CSS framework
5. Add placeholder content

### Iterative Development
1. **Phase 1**: Static HTML/CSS structure
2. **Phase 2**: Add images and content
3. **Phase 3**: Implement contact form with photo upload
4. **Phase 4**: Testing and optimization
5. **Phase 5**: Deploy and monitor

### Testing Checklist
- [ ] Mobile responsiveness (iPhone, Android)
- [ ] Photo upload functionality
- [ ] Form submission and email delivery
- [ ] Cross-browser compatibility (Chrome, Safari, Firefox)
- [ ] Page load speed (<3 seconds)
- [ ] SEO meta tags
- [ ] Accessibility (WCAG 2.1 AA)

### Deployment Options
- **Static Hosting**: Netlify, Vercel, GitHub Pages (if form service used)
- **Traditional Hosting**: Sakura, Xserver, Lolipop (popular in Japan)
- **With Backend**: VPS or shared hosting with PHP/Node.js support

## AI Assistant Guidelines

### When Working on This Project

1. **Always Read Before Editing**
   - Review existing files before making changes
   - Understand the context and purpose of code

2. **Maintain Japanese Content**
   - Keep all user-facing text in Japanese
   - Ensure proper character encoding
   - Test Japanese input in forms

3. **Preserve Brand Voice**
   - Maintain warm, approachable tone
   - Emphasize trustworthiness and local connection
   - Use the established catchphrases

4. **Photo Upload Priority**
   - This is a critical feature - test thoroughly
   - Ensure mobile compatibility
   - Provide clear user feedback

5. **Mobile-First**
   - Test on mobile viewports first
   - Ensure touch targets are large enough (44x44px minimum)
   - Optimize images for mobile networks

6. **Performance Matters**
   - Keep bundle sizes small
   - Optimize images automatically
   - Lazy load below-the-fold content

7. **Local SEO Focus**
   - Include location keywords (岡崎, 愛知, etc.)
   - Add structured data for local business
   - Optimize for "near me" searches

### Common Tasks

#### Adding New Service
1. Add to appropriate section (tatami or handyman)
2. Include icon or image
3. Write brief, friendly description
4. Update contact form dropdown if needed

#### Updating Content
1. Locate content in HTML
2. Preserve HTML structure and classes
3. Ensure Japanese text displays correctly
4. Test on mobile after changes

#### Optimizing Images
1. Resize to appropriate dimensions
2. Convert to WebP with JPG fallback
3. Add descriptive alt text in Japanese
4. Use lazy loading attribute

## Project-Specific Conventions

### Naming Conventions
- **Files**: Use lowercase with hyphens (e.g., `tatami-services.html`)
- **CSS Classes**: Use BEM or descriptive names (e.g., `.hero-section`, `.service-card`)
- **IDs**: Match section names (e.g., `#services`, `#contact`)
- **Images**: Descriptive names (e.g., `owner-portrait.jpg`, `tatami-before.jpg`)

### Color Palette (Suggested)
- Primary: Warm wood tones (#8B7355, #D4A574)
- Secondary: Tatami green (#7A9D54, #92B05D)
- Accent: Warm yellow/gold (#F4C430)
- Text: Dark charcoal (#2C2C2C)
- Background: Off-white (#F9F7F4)

### Typography Scale
- Headings: Bold, 1.5-2.5rem
- Body: 16px base (1rem)
- Small: 0.875rem
- Line height: 1.7-2.0 for Japanese text

## Security Considerations

1. **Form Submission**
   - Implement CSRF protection
   - Validate and sanitize all inputs
   - Limit file upload sizes
   - Check file types (images only)

2. **Email Handling**
   - Don't expose email addresses in plain text (use form)
   - Rate limit form submissions
   - Implement spam protection (reCAPTCHA or honeypot)

3. **Contact Information**
   - Be careful with personal phone numbers
   - Consider using a business line
   - Don't expose unnecessary personal information

## Future Enhancements (Post-Launch)

- [ ] Blog section for tatami care tips
- [ ] Customer testimonials/reviews
- [ ] Before/after gallery
- [ ] Online booking system
- [ ] Multilingual support (if needed for foreign residents)
- [ ] Chat widget for quick questions
- [ ] Google My Business integration

## Resources

### Design Inspiration
- Search for "和風 ホームページ" (Japanese-style websites)
- Look at other local service businesses in Japan
- Browse 畳店 (tatami shop) websites

### Japanese Web Standards
- Consider Japanese design preferences (more text, detailed info)
- Include fax number if targeting older demographic
- Mobile payment options (PayPay, LINE Pay) for future

### Testing Tools
- Google PageSpeed Insights
- Mobile-Friendly Test
- WAVE Accessibility Checker
- GTmetrix for performance

## Questions & Clarifications Needed

Before implementation, confirm:
1. Preferred technology stack
2. Hosting provider/budget
3. Domain name
4. Form submission method (email, database, service)
5. Analytics requirements (Google Analytics?)
6. Timeline for content (photos, final text)

## Contact & Support

For questions about this project structure or conventions, refer to:
- This CLAUDE.md file
- Project owner/stakeholder
- Development team documentation

---

**Last Updated**: 2026-01-22
**Repository**: atsushi (Imai Tatami Shop Homepage)
**Status**: Initial Documentation - Ready for Development
