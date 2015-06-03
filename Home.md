# MW Business Details

This plugin is designed to ease the process of storing important customer information as well as making all information repeatable, and flexible.

All plugin options are accessible using:

` <?php $myOption = get_option( 'my_option' ); var_dump($myOption); ?>`

$addresses = get_option( 'business_address' );

		foreach ($addresses as $addressName => $addressDetails) {

			if ( $addressName == 'watford' ) {

				$line1 = $addressDetails['street_address'];
				$line2 = $addressDetails['address_locality'];
				$line3 = $addressDetails['address_region'];
				$pc = $addressDetails['postal_code'];

				echo '<div class="address"><ul>';

				echo '<li>'.$line1.'</li>';
				echo '<li>'.$line2.'</li>';
				echo '<li>'.$line3.'</li>';
				echo '<li>'.$pc.'</li>';

				echo '</ul></div>';
			}

		}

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

* company_name _// will grab the site name, unless changed in plugin_
* business_logo _// company logo array_
* business_logo_id _// company logo image id_
* show_login_logo _// if checked, enables logo to be shown on wp-admin page_
* imgWidth _// allows WP to crop the logos width_
* imgHeight _// allows WP to crop the logos height
* favicon _// favicon array_
* favicon_id _// favicon image id_
* apple_touch _// apple touch icon array_
* apple_touch_id _// apple touch icon id_
* autoTracking _// turns event tracking script on_
* showTrackingAlert _// enabled a javascript alert to prompt which ID you've clicked on_
* analytics_profile _// UA-XXXXXXXX_
* tel_no _// main company telephone number_
* fax_no _// fax number_
* alt_no _// alt number_
* company_no _// company number, usually found on companies house_
* e-mail_address _// uses email the site was started with, unless overtyped and saved_
* mw_typekit _// add typekit script for fonts_
* mw_google_font _// add google web font script for fonts_
* mw_edge _// add edge script for fonts_

## Map Settings

This plugin is integrated with a Google Map functionality. Here, you can choose whether to show a particular address - or if you have more than one address, you can opt to "Show All" and the plugin will generate a multi-map.

You can also control the map zoom level, map marker icon, radius colour and distance, infowindow and much more!

Below, is a list of options that you can access using get_option();

* mapShowPage _// choose pages that map will featured on_
* addressChoice _// choose the maps default address_
* zoom _// control google map zoom_
* mapMarker _// decide on marker or radius_
* pin _// use default pin, or custom uploaded pin_
* pinImage _// image id of the above decision_
* markerWidth _// limit pin width_
* markerHeight _// limit pin height_
* radiusDistance _// stores how big radius will be_
* radius_colour_hex _// stores radius colour_
* showInfoWindow _// true/false on whether to show window_
* mapStyle _// allows user to choose grey, pale, colourful, or a custom map_
* customMap _// add in custom map style_

## Social Settings

Within social, you can control Facebook, Twitter, LinkedIn, Google Plus account details - as well as many more. An iconfont library can be enqueued to manage the icons, as well as a prewritten CSS file that can be switched on and off.

Below, is a list of options that you can access using get_option();

* mwSocialStyles _// enqueue plugin css for social_
* mwSocialIcons _// enqueue plugin iconfont for social icons_
* twitter _// twitter..._
* facebook _// facebook..._
* linkedIn _// linkedin..._
* googlePlus _// googlePlus..._
* newSocialNetwork _// array of any ajax created social networks_

"newSocialNetwork" creates an array of any new social media accounts that are added to the plugin. Access this by using a foreach loop.

## Opening Times

Here, you can decide how to format your opening times as well as manage the times shown.

Below, is a list of options that you can access using get_option();

* openingTimeFormat _// stores format choice_
* twentyFourSeven _// 24-7 formatting_
* monFriTimes _// mon-fri formatting_
* monday _// monday opening times_
* tuesday _// tuesday opening times_
* wednesday _// wednesday opening times_
* thursday _// thursday opening times_
* friday _// friday opening times_
* saturday _// saturday opening times_
* sunday _// sunday opening times_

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