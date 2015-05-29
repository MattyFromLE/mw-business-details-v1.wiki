# MW Business Details

This plugin is designed to ease the process of storing important customer information as well as making all information repeatable, and flexible.

All plugin options are accessible using:

` <?php $myOption = get_option( 'my_option' ); var_dump($myOption); ?>`

## Address Details

In this section, you're able to add as many addresses as you'd like. The longitude and latitude fields are completed automatically - you can overwrite these should it not be the correct location.

At the bottom of this section, there is a shortcode generator. Use this to create the shortcode that you can either use within the WYSIWYG editor, or your page template.

Below, is a list of options that you can access using get_option();

* businessType _// eg: LocalBusiness_
* main_address _// dictates which address is shown in schema markup as default_
* business_address _// array of addresses_

The plugin will create an array of all addresses added, which is accessible using "business_address". To access all addresses, you would need to use a foreach loop, and match the key to get a specific address.

## Company Details

Here, you can control the company logo, favicon, apple touch icon, main contact information, google analytics tracking number and font choices. 

Below, is a list of options that you can access using get_option();

* company_name 
* business_logo
* business_logo_id
* show_login_logo
* imgWidth
* imgHeight
* favicon
* favicon_id
* apple_touch
* apple_touch_id
* autoTracking 
* showTrackingAlert 
* analytics_profile 
* tel_no 
* fax_no 
* alt_no 
* company_no 
* e-mail_address
* mw_typekit 
* mw_google_font mw_edge

## Map Settings

This plugin is integrated with a Google Map functionality. Here, you can choose whether to show a particular address - or if you have more than one address, you can opt to "Show All" and the plugin will generate a multi-map.

You can also control the map zoom level, map marker icon, radius colour and distance, infowindow and much more!

Below, is a list of options that you can access using get_option();

* mapShowPage
* addressChoice
* mapShow
* zoom
* mapMarker
* pin
* pinImage
* markerWidth
* markerHeight
* radiusDistance
* radius_colour_hex
* showInfoWindow
* mapStyle
* customMap

## Social Settings

Within social, you can control Facebook, Twitter, LinkedIn, Google Plus account details - as well as many more. An iconfont library can be enqueued to manage the icons, as well as a prewritten CSS file that can be switched on and off.

Below, is a list of options that you can access using get_option();

* mwSocialStyles
* mwSocialIcons
* twitter
* facebook
* linkedIn
* googlePlus
* newSocialNetwork

"newSocialNetwork" creates an array of any new social media accounts that are added to the plugin. Access this by using a foreach loop.

## Opening Times

Here, you can decide how to format your opening times as well as manage the times shown.

Below, is a list of options that you can access using get_option();

* openingTimeFormat
* twentyFourSeven
* monFriTimes
* monday
* tuesday
* wednesday
* thursday
* friday
* saturday
* sunday

### Shortcodes

**General**
* Company Name: `[companyName]`
* Company Logo: `[companyLogo]` 
* Company Number: `[companyNumber]`

**Contact Details**
* E-Mail: `[email]`  
* Main Number: `[mainNumber id="page-name"]`
* Alternate Number: `[altNumber id="page-name"]`
* Fax Number: `[faxNumber]`
* List all Numbers: `[listNumbers]`
* Get Specific Number: `[getNumber address="required" id="required" title="required"]`

**Address Details**
* Get Specific Address: `[getNumber address="required" id="required" title="required"]`
* Full Schema: `[fullSchema id="required"]`

**Google Map**
* Get Map: `[getMap address="required"]`

**Social Links**
* Social: `[socialLinks title="required" schema="hide/show" id="required"]`

**Opening Times**
* Opening Times: `[openingTimes title="required" schema="hide" id="required"]`

On the plugin, there is a help page where all of the above shortcodes are included in a "shortcode generator". On the "Address Section" - I have also included a getNumber and getAddress shortcode generator.