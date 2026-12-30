# Befero CMP – Cookie Consent Banner & Google Consent Mode v2

Add a customizable cookie consent banner to your website. The tag sets Google Consent Mode v2 defaults on page load and updates them when Befero restores a stored choice or a visitor changes their preferences.

## Install

1. [Download the template](https://raw.githubusercontent.com/Befero-com/befero-gtm-template/main/template.tpl). In your GTM web container, go to **Templates → Tag Templates → New**, open the menu, and choose **Import**.
2. Create a tag with **Befero CMP – Cookie Consent Banner & Google Consent Mode v2**.
3. In Befero, go to **Widgets → Cookie banner → Install** and copy your **Website ID** into the tag.
4. Use **Consent Initialization – All Pages** as the trigger, then verify the setup with GTM Preview. Use one CMP installation on each page so one integration sets the consent defaults.

For optional GTM tags, trigger them on `befero_consent_update` and configure the appropriate additional consent checks. For example, a functional tag can require `functionality_storage`.

To install video embeds, popups, and web push, use the [separate Befero embed tag](https://github.com/Befero-com/befero-embed-gtm-template).

[Befero](https://befero.com/) · [Report an issue](https://github.com/Befero-com/befero-gtm-template/issues)
