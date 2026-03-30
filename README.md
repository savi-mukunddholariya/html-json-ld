# JSON-LD Structured Schema Examples

This project demonstrates how to implement JSON-LD structured data markup in HTML pages.

## What is JSON-LD?

**JSON-LD** (JSON for Linking Data) is a way to encode linked data using JSON. It's used to mark up web pages with structured data that search engines, social media platforms, and other web applications can easily understand.

## Files Included

### 1. `index.html`
Basic introduction to JSON-LD with examples of:
- Organization schema
- Article schema
- Overview of common schema types

### 2. `product.html`
E-commerce example with:
- Product schema with pricing and availability
- Aggregate rating information
- Review schema

### 3. `events.html`
Complex schemas including:
- Event schema with dates, location, and organizers
- LocalBusiness schema with opening hours
- Address and contact information

## How JSON-LD Works

1. **Placement**: Add `<script type="application/ld+json">` tags in the `<head>` section
2. **Format**: Write valid JSON that follows schema.org vocabulary
3. **Visibility**: Structured data is invisible to users but visible to search engines
4. **Validation**: Use Google's Rich Results Test to validate your markup

## Common Schema Types

| Type | Use Case |
|------|----------|
| Organization | Company/website information |
| Article | Blog posts, news articles |
| Product | E-commerce items |
| Event | Conferences, meetings, shows |
| LocalBusiness | Restaurants, shops, services |
| Person | Individual profiles |
| Review | Customer/product reviews |
| Recipe | Cooking instructions |
| Movie | Film information |
| FAQPage | Frequently asked questions |

## Key Benefits

✅ **Better SEO**: Search engines understand your content better  
✅ **Rich Results**: Enables special search result features (ratings, reviews, etc.)  
✅ **Social Sharing**: Improves how pages appear when shared on social media  
✅ **Machine Readable**: Helps automated systems understand your content  

## Schema.org Reference

Visit [schema.org](https://schema.org) for complete documentation on all available schema types and properties.

## Testing Your Markup

Use Google's free tools to validate your JSON-LD:
- **Google Rich Results Test**: https://search.google.com/test/rich-results
- **Google Structured Data Testing Tool**: https://search.google.com/structured-data/testing-tool

## Example Validation Steps

1. Open one of the HTML files in a browser
2. Go to Google Rich Results Test
3. Paste the file URL or source code
4. View the detected structured data
5. Check for any errors or warnings

## Next Steps

- Modify the examples with your own data
- Add more schema types as needed
- Combine multiple schema types on a single page
- Test with Google's validation tools

---

**Note**: These are basic examples. For production use, ensure all data is accurate and follows the complete schema.org specifications.
