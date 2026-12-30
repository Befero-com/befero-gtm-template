# Befero Cookie Banner for Google Tag Manager

This web tag installs the Befero Cookie Banner and sets Google Consent Mode v2 defaults. It updates consent when the visitor makes a choice.

## Install

1. Download `template.tpl`. In your GTM container, go to **Templates → Tag Templates → New**, open the menu, and choose **Import**.
2. Create a tag with **Befero Cookie Banner**.
3. In Befero, go to **Widgets → Cookie banner → Install** and copy your **Website ID** into the tag.
4. Use **Consent Initialization – All Pages** as the trigger, then verify the setup with GTM Preview.

For optional GTM tags, trigger them on `befero_consent_update` and configure the appropriate additional consent checks. For example, a functional tag can require `functionality_storage`.

[Befero](https://befero.com/) · [Report an issue](https://github.com/markoss20/befero-gtm-template/issues)
