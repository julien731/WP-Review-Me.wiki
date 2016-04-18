WP Review Me integrates with EDD. What this integration provides is an automated way of generating discount codes in exchange for a review.

To create a review action using the EDD integration, two things are required:

1. The use of the `WRM_EDD` class to instantiate WP Review Me
2. The installation of a tiny "bridge" plugin on the EDD store

## The `WRM_EDD` Class

This class simply extends the main class, which means that all settings (basic and advanced) are available.

In addition to these settings, 3 additional settings are available (and some mandatory).

The basic arguments are passed in the first parameter of the class, just like `WRM_WordPress` does. The two extra, and mandatory arguments to pass along are:

- `edd_url` *(string)*: the URL of the EDD shop (eg. http://myshop.com)
- `edd_discount` *(array)*: the details of the discount code to be automatically created
  - `type` *(string)*: the type of discount to create (`percentage` or `flat`)
  - `amount` *(int)*: the amount to discount (in % or as a flat amount)
  - `validity` *(int)*: the number of days for which the discoun code will be valid

#### Example

```
new WRM_EDD(
	array(
		'days_after'   => 15,
		'type'         => 'plugin',
		'slug'         => 'awesome-support',
		'edd_url'      => 'http://myshop.com/',
		'edd_discount' => array(
			'type'     => 'percentage',
			'amount'   => 20,
			'validity' => 10,
		)
	)
);
```

### E-Mail

Because we need to give the user his discount code, an e-mail is automatically sent after the discount code has been created. While all values have defaults, you can customize the e-mail entirely. All customizations are done by using the second parameter that the `WRM_EDD` takes.

- `$email` *(array)*
  - `body` *(string)*: the body of the e-mail
  - `subject` *(string)*: the subject of the e-mail
  - `from_name` *(string)*: name of the sender
  - `from_email` *(string)*: e-mail address of the sender

The e-mail will be sent using `wp_mail()`.

#### Example

```
new WRM_EDD(
	array(
		'days_after'   => 15,
		'type'         => 'plugin',
		'slug'         => 'awesome-support',
		'edd_url'      => 'http://awesome-support.dev/',
	), array(
		'subject' => '20% Off of Any Awesome Support Addon!',
		'from_name' => 'Awesome Support',
		'from_email' => 'hello@themeavenue.net',
		'body' => '<p>Hi,</p><p>From our entire team, many thanks for your review.</p><p>While you just spent a few minutes writing it, your testimonial will be a big help to us.</p><p>Many users don\'t realize it but reviews are a key part of the promotion work for Awesome Support. This allows us to increase our user base, and thus get more support for improving the plugin.</p><p>As a thank you from us, please find hereafter your discount code for a {{amount}} discount valid until {{expiration}}:</p><p>Your discount code: <strong>{{code}}</strong></p><p>Enjoy the product!<br>Team Awesome Support</p>'
	)
);
```

## The Bridge Plugin

In order for your EDD shop to be able to listen to the discount codes requests, you must install a tiny plugin that will listen to incoming requests and create discount codes when needed.

Copy the file `wp-review-me/samples/plugin-edd.php` and place it on your EDD shop server, at the root of your plugins directory (most likely in `wp-content/plugins`).

Then head over to your admin and click *Plugins*. You should see a plugin called *WP Review Me EDD Bridge*. Activate it and you're done.

![WP Review Me EDD Bridge](http://i.imgur.com/o5tPSGn.png)