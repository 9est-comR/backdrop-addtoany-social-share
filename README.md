# Backdrop AddToAny Social Share

A simple, reusable social sharing solution for Backdrop CMS 1.x using AddToAny.

This project allows Backdrop CMS administrators to add social sharing buttons to their websites without developing or installing a custom Backdrop module.

The solution uses a reusable Custom Block with HTML, CSS, and JavaScript.

## Features

- Facebook sharing
- LINE sharing
- X sharing
- WhatsApp sharing
- Pinterest sharing
- LinkedIn sharing
- Email sharing
- AddToAny Universal Share
- Customizable button styles
- Responsive design for mobile devices
- Content Type visibility control
- Reusable Custom Block
- No custom Backdrop module required

## Requirements

- Backdrop CMS 1.x
- AddToAny service
- Custom Block with Raw HTML support

## Installation

1. Log in to your Backdrop CMS administration panel.
2. Navigate to **Administer → Structure → Layouts**.
3. Open an existing layout for content pages, or click **+ Add new layout** to create one:
   - Enter a layout name (for example, `Node Layout`).
   - Select your preferred layout template.
   - Set **Path** to `node/%` so the layout applies to content nodes.
   - *(Optional)* Add a layout **Visibility condition** (such as `Node: Type is Article`) if you want this layout to apply only to specific content types.
   - Click **Create layout**.
4. In the region where you want the buttons to appear (for example, **Content**, below **Main page content**), click **Add block** and select **Add custom block**.
5. Set **Block title type** to **No title** (the provided HTML already includes a heading).
6. Select **Raw HTML** as the text format so Backdrop does not strip the `<style>` and `<script>` tags.
7. Copy and paste the complete code from `code/addtoany-social-share.html` into the block content field.
8. *(Optional)* Configure **Visibility conditions** on the block to control which content types display the sharing buttons (for example, excluding Basic Page).
9. Click **Add block**, verify the block placement, and click **Save layout** at the bottom of the page (changes are not saved until you click **Save layout**).
10. Clear the Backdrop cache if needed and test the sharing buttons on your website.

## Content Type Visibility

The block can be configured to display on selected content types while excluding Basic Page.

Backdrop CMS Visibility Conditions allow administrators to control where the sharing buttons appear without modifying the original AddToAny functionality.

## Customization

The complete implementation is provided in a single HTML file containing:

- HTML markup
- CSS styling
- JavaScript configuration
- AddToAny script loading

You can customize the sharing services, button appearance, colors, spacing, and responsive behavior.

## Disclaimer

This is an independent community implementation example.

It is not an official AddToAny or Backdrop CMS project.

AddToAny is an external service. Its scripts, availability, and terms are governed by AddToAny.

## Compatibility

Developed for Backdrop CMS 1.x.

Test the implementation with your own Backdrop installation, theme, and HTML filtering configuration.

## License

See the [LICENSE](LICENSE) file for licensing information.
